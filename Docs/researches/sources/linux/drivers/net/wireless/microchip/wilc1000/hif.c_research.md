# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/hif.c

## Purpose
This file implements the WILC1000 host-interface command layer. It translates cfg80211/netdev operations into firmware WID packets, manages asynchronous work and timers, handles scan/connect firmware events, installs keys, controls remain-on-channel, AP station/beacon state, multicast filtering, power management, tx power, and external authentication.

## Important APIs/data structures
- `struct host_if_msg` wraps asynchronous work, a target VIF, message body, completion state, and handler.
- Public APIs include scan/connect/disconnect, key installation (`wilc_add_ptk()`, `wilc_add_rx_gtk()`, `wilc_add_igtk()`), channel/config/statistics, remain-on-channel, frame registration, beacon/station operations, multicast, power, tx power, HIF init/deinit, and firmware event receivers.
- `struct host_if_drv` from `hif.h` stores scan/connect/remain-on-channel state and timers.
- WID arrays are the primary firmware command format.

## Control flow
Synchronous cfg80211 requests generally build one or more `struct wid` entries and call `wilc_send_config_pkt()`. Scans program probe IEs, scan type, optional passive scan duration, channel list, and start request, then arm a scan timer. Connection builds MFP, association IEs, security/auth type, and extended join request, sets HIF state, and arms a connection timeout.

Firmware events enter through `wilc_network_info_received()`, `wilc_gnrl_async_info_received()`, and `wilc_scan_complete_received()`. They resolve a firmware interface index to a VIF under SRCU, allocate work on the ordered HIF workqueue, and complete scan/connect callbacks or external-auth requests. Timer callbacks also enqueue work for scan timeout, connection timeout, and remain-on-channel expiry.

## Dependencies
The file depends on `netdev.h`, `hif.h`, `fw.h`, `wlan_cfg.h`, `wlan.h`, cfg80211 parsing helpers, timers, workqueues, and unaligned/endian helpers. It assumes `wilc->hif_workqueue`, VIF list SRCU, and config-packet serialization are initialized by cfg80211/netdev setup.

## Integration points
`cfg80211.c` calls this file for all wireless operations. `netdev.c` initializes/deinitializes HIF state and dispatches firmware events from lower WLAN code. Firmware WID constants and packet send routines are provided by the WLAN configuration layer.

## Risks
The code is asynchronous and pointer-lifetime sensitive: scan/connect callbacks, timers, VIF teardown, and workqueue flushing must be ordered. Several WID payloads are dynamically allocated and require precise free ownership. Interface IDs are one-based in firmware and zero-based in driver state. Some functions directly use caller-owned buffers in WIDs, so command send semantics must remain synchronous for those buffers.

## Test/build signals
Build should cover all cfg80211 callback users and WID constants. Runtime validation includes scan completion/abort, connection success/failure/timeout, external SAE auth, key installation, AP station management, remain-on-channel expiry, multicast filter changes, and clean HIF deinit without timer/work use-after-free.
