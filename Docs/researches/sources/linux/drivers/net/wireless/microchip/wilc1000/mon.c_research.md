# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/mon.c

## Purpose
This file implements WILC1000 monitor-mode support. It creates a radiotap netdevice, wraps received management frames with radiotap headers, handles monitor TX by stripping radiotap headers, routes management frames to firmware management TX, and forwards other frames to the real netdev data path.

## Important APIs/data structures
- `wilc_wfi_monitor_rx()` injects firmware management frames into the monitor netdev.
- `wilc_wfi_init_mon_interface()` allocates and registers the monitor netdevice.
- `wilc_wfi_deinit_mon_interface()` unregisters it.
- Local radiotap header structs describe RX and TX-callback radiotap metadata.
- `struct wilc_wfi_mon_priv` stores the backing real netdev.

## Control flow
RX checks that the monitor device exists and is running, inspects the WILC host header for management callback/ACK status, allocates an skb, prepends the appropriate radiotap header, and passes it to `netif_rx()`. TX strips the radiotap header; broadcast deauth-like frames are locally echoed with TX status radiotap, frames whose source and BSSID match are sent as management packets, and other frames are sent through `wilc_mac_xmit()` on the real netdev.

## Dependencies
The file depends on `cfg80211.h`, which includes netdev and WILC structures. It uses radiotap, skb, netdevice, WILC packet header fields, and WLAN TX queue helpers.

## Integration points
`cfg80211.c` creates/deletes monitor interfaces when requested and when AP/GO mode changes. `netdev.c` calls `wilc_wfi_monitor_rx()` when a VIF has monitor mode active. Management TX reuses the common WILC management queue.

## Risks
Monitor TX assumes enough frame bytes for address offsets after stripping radiotap. Return values from `ndo_start_xmit` use negative errno-like values in some paths rather than conventional `netdev_tx_t` values. Radiotap metadata is minimal and fixed-rate. Registration cleanup must avoid leaving `wl->monitor_dev` stale after failures.

## Test/build signals
Runtime validation includes creating a monitor interface, seeing radiotap-wrapped management frames, transmitting management frames through monitor mode, and clean unregister on AP/GO teardown. Build validation comes through `wilc1000-objs`.
