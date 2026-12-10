# Excitel GX Earth 2022 Bridge Mode + OpenWrt (JioRouter / IPQ95xx) Setup Guide

This guide documents how to put an **Excitel GX Earth 2022 / Titanium E20 ONT** (`192.168.0.1`) into Bridge Mode and configure an **OpenWrt router** (`192.168.1.1`) to dial PPPoE cleanly—including the exact fixes for MAC conflicts, `qcom_ppe` link flaps, DNS, flow offloading, and IPv6 readiness.
  >I've configured my excitel router subnet to 192.168.0.1/24 and the openwrt one to 192.168.1.1/24. Just do the setup according to your own subnets.
---

## Prerequisites
Before starting, note down:
1. **Excitel PPPoE Username & Password**.
2. **ONT WAN MAC Address**.
   > **Important:** Go to this [link](https://selfcare.north.excitel.in/profile) and login and copy the **MAC Address** not the ONU.
3. **Disable TR069** - Go to `http://192.168.0.1/tr069config.asp` and disable TR069 Daemon and EnableCWMP.

---

## Step 1: Disable the ONT's Built-in PPPoE (`ppp0_nas0_0`)
1. Log in to the Excitel ONT admin page at `http://192.168.0.1`.
2. Navigate directly to the multi-WAN page:
   ```text
   http://192.168.0.1/admin/multi_wan_generic.asp?if=pon
   ```
3. Select the existing PPPoE profile **`ppp0_nas0_0`**.
4. Disable/uncheck **Enable** (`enable = 0`) and apply/save so the ONT stops dialing PPPoE itself.

---

## Step 2: Enable Bridge Mode on `nas0_1` (with VLAN Disabled)
On the same `/admin/multi_wan_generic.asp?if=pon` page:

1. Select **`nas0_1`** from the WAN connection dropdown.
2. Open Browser DevTools (`F12` → **Console**) and run the following script to force **Bridge Mode**, **disable VLAN**, bind whatever lan port is free, and submit the form:
>(After enabling bridge mode you can only access the excitel router by physically connecting to the other unbined port so make sure you never bind both lan ports in case you've disable wifi on it otherwise you'll need to reset the router and start again)
```javascript
f = document.ethwan;
f.adslConnectionMode.disabled = false;
f.adslConnectionMode.value = '0';      // Bridged
adslConnectionModeSelection(false);
f.chEnable[0].checked = true;          // Admin Status = Enable
f.mtu.value = '1492';
f.vlan.disabled = false;
f.vlan.checked = false;                // Disable VLAN
f.vid.value = '0';
[...document.querySelectorAll('input[name=chkpt]')]
  .forEach((c, i) => c.checked = (i === 0)); // LAN1; use i===1 for LAN2
```

3. Click **Apply Changes** on the page, then **reboot the ONT** from its admin UI so the bridge configuration and port binding take effect cleanly.

---

## Step 3: Connect & Configure OpenWrt (`192.168.1.1`)
1. Connect an Ethernet cable from **LAN1** (the bridged port) on the ONT to the **WAN** port on your OpenWrt router.
2. SSH into OpenWrt (`ssh root@192.168.1.1`) and apply the following configuration:

### A. WAN PPPoE & Custom IPv4 DNS
```sh
uci set network.wan.device='wan'
uci set network.wan.proto='pppoe'
uci set network.wan.username='YOUR_PPPOE_USERNAME'
uci set network.wan.password='YOUR_PPPOE_PASSWORD'
uci set network.wan.service='excitel'
uci set network.wan.mtu='1492'
uci set network.wan.force_link='1'
uci set network.wan.norelease='1'
uci set network.wan.ipv6='1'
uci set network.wan.peerdns='0'
uci delete network.wan.dns 2>/dev/null
uci add_list network.wan.dns='1.1.1.1'
uci add_list network.wan.dns='9.9.9.9'
```

### B. Clone the ONT's WAN MAC Address
Replace `@device[2]` if your `wan` device section index differs (check with `uci show network | grep "name='wan'"`):
```sh
uci set network.@device[2].macaddr='CLONED_MAC_ADDRESS'
uci set network.@device[2].ipv6='1'
```

### C. Dedicated `wan6` Interface (Ready for Excitel IPv6)
```sh
uci set network.wan6=interface
uci set network.wan6.proto='dhcpv6'
uci set network.wan6.device='@wan'
uci set network.wan6.reqaddress='try'
uci set network.wan6.reqprefix='auto'
uci set network.wan6.peerdns='0'
uci delete network.wan6.dns 2>/dev/null
uci add_list network.wan6.dns='2606:4700:4700::1111'
uci add_list network.wan6.dns='2620:fe::fe'

uci set network.lan.ip6assign='64'
uci commit network
```
Add `wan6` to the `wan` firewall zone:
```sh
uci del_list firewall.@zone[1].network='wan6' 2>/dev/null
uci add_list firewall.@zone[1].network='wan6'
uci commit firewall
```

### D. Software Flow Offloading (Recommended when SQM is OFF)
```sh
uci set firewall.@defaults[0].flow_offloading='1'
uci commit firewall
```
*(Note: Do not use `flow_offloading='1'` together with SQM—disable flow offloading if you re-enable SQM.)*

### E. Lock `wan` Auto-Negotiation to `1000baseT/Full` (`qcom_ppe` Fix)
If your Qualcomm `qcom_ppe` router experiences random 2–4 second `wan: Link is Down` drops, restrict auto-negotiation to `1000baseT/Full` only:
```sh
ethtool -s wan advertise 0x020
grep -q 'advertise 0x020' /etc/rc.local || sed -i '/^exit 0/i ethtool -s wan advertise 0x020' /etc/rc.local
```

### F. Reload Services
```sh
/etc/init.d/network reload
/etc/init.d/firewall reload
```

---

## Step 4: Verification & Troubleshooting
- **Check PPPoE status:**
  ```sh
  ubus call network.interface.wan status
  ```
  You should see `"up": true` and `"l3_device": "pppoe-wan"`.
- **Check `wan` physical link:**
  ```sh
  ethtool wan | grep -E 'Speed|Duplex|Link detected'
  ```
  Should show `1000Mb/s`, `Full`, `Link detected: yes`.
- **If `pppd` times out waiting for PADO:**
  - Verify `nas0_1` on the ONT has **VLAN disabled** (`vlan: 0, vid: 0`) and **LAN1** bound (`itfGroup: 1`).
- **If `wan6` stays `pending`:**
  - Excitel may not have IPv6 enabled on your account/BNG yet (if `pppd` debug logs show `Protocol-Reject for 'IPv6 Control Protocol' (0x8057)`). Once Excitel enables IPv6 on their side, `wan6` will connect automatically.
