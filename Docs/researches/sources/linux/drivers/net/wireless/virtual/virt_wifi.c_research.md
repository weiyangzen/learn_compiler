# Research: sources/linux/drivers/net/wireless/virtual/virt_wifi.c

## Purpose
`virt_wifi.c` implements a virtual Wi-Fi rtnetlink link type that wraps an existing Ethernet lower device and exposes it as a station-mode cfg80211 wireless device. It does not simulate a full 802.11 radio like hwsim; instead, it provides enough wiphy, scan, connect, station, TX, and RX behavior for systems that need a wireless-looking network interface backed by ordinary Ethernet forwarding.

## Important APIs/Data Structures
- `common_wiphy` is a module-wide `struct wiphy` shared by all `virt_wifi` netdevices.
- `struct virt_wifi_wiphy_priv` stores one pending scan request, delayed scan-result work, and deletion state.
- Static 2.4 GHz and 5 GHz channel/rate/band definitions advertise minimal HT/VHT capabilities.
- `fake_router_bssid` and `VIRT_WIFI_SSID` define the single fake AP that scans and connects can report.
- `struct virt_wifi_netdev_priv` stores delayed connect work, lower/upper netdev pointers, TX counters, requested SSID/BSSID, link-up/connected/deleting state.
- `virt_wifi_cfg80211_ops` exposes scan, connect, disconnect, get-station, and dump-station callbacks.
- `virt_wifi_ops` exposes netdev open, stop, xmit, and iflink callbacks.
- `virt_wifi_link_ops` registers the rtnetlink kind `"virt_wifi"` and owns newlink/dellink setup.

## Control Flow
Module initialization generates a locally administered fake router BSSID, registers a netdevice notifier, creates and registers the shared wiphy, then registers the rtnl link kind. Cleanup unregisters the link kind, destroys the wiphy, and removes the notifier.

Creating a `virt_wifi` link requires `IFLA_LINK`. `virt_wifi_newlink()` resolves the lower device, validates MTU, registers an RX handler on the lower device, inherits the lower MAC address, allocates `wireless_dev` state pointing at the shared wiphy, registers the upper netdevice, links it as an upper device, initializes delayed connect work, and pins the module.

Scanning is asynchronous. `virt_wifi_scan()` records the request and schedules `virt_wifi_scan_result()` two seconds later. The worker reports a single fake BSS through `cfg80211_inform_bss()` and completes the scan with `cfg80211_scan_done()`. Scan cancellation completes any outstanding request as aborted.

Connecting is also asynchronous. `virt_wifi_connect()` records the requested SSID and optional BSSID, schedules delayed work, and informs the fake BSS when no BSSID was supplied. `virt_wifi_connect_complete()` succeeds only if the interface is up, the SSID is `"VirtWifi"`, and any requested BSSID matches `fake_router_bssid`; it then reports the result to cfg80211 and turns carrier on. Disconnect cancels pending connect work, reports cfg80211 disconnect, clears connection state, and turns carrier off.

TX from the upper device increments counters, drops while disconnected, and otherwise sends the SKB through the lower device. RX is handled on the lower device; when connected, `virt_wifi_rx_handler()` redirects received SKBs to the upper device as host packets.

Deletion cancels scan/connect work, unregisters the lower RX handler, unlinks the upper device, queues unregister, and releases the module reference. A netdevice notifier deletes the virt_wifi upper device automatically if the lower device unregisters.

## Dependencies
- cfg80211/wiphy APIs for wireless capability advertising, scan/connect events, BSS reporting, station information, and `wireless_dev` attachment.
- rtnetlink and netdevice stacking APIs for custom link creation, upper/lower relationships, RX handlers, carrier state, MTU validation, and notifier cleanup.
- SKB forwarding and Ethernet helpers for normal netdevice operation.
- Delayed work for simulated scan and connect latency.

## Integration Points
- Users create the interface through rtnetlink using kind `"virt_wifi"` and an existing lower device index.
- nl80211/cfg80211 tools see the upper device as a station-mode wireless interface on the shared wiphy.
- The lower Ethernet device carries actual packet traffic once the virtual station is connected.
- The netdevice notifier couples the virtual upper lifetime to the lower device lifetime.

## Risks
- `common_wiphy` is shared across all links, so scan state is serialized at the wiphy level and can return `-EBUSY`.
- The fake AP model is intentionally narrow: only one SSID/BSSID combination can connect, and station metrics are synthetic.
- RX handler registration allows only one handler on the lower device; creation fails if another feature already owns it.
- Delayed work must be canceled during stop/delete to avoid completing cfg80211 events after teardown.
- TX drops disconnected traffic without freeing/requeuing beyond normal netdev return semantics, so callers depend on expected `NET_XMIT_DROP` behavior.

## Test/Build Signals
- Build requires cfg80211, rtnetlink, netdevice, and Ethernet helper APIs.
- Runtime smoke tests should cover `ip link add link <lower> type virt_wifi`, `iw dev` visibility, scans returning the `VirtWifi` BSS, successful connection to that SSID, station dump showing TX counters/signal/bitrate, packet forwarding over the lower device, disconnect behavior, and automatic upper-device cleanup when the lower device unregisters.
