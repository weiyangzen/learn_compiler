# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/hif.h

## Purpose
This header defines the WILC1000 host-interface state model, operation modes, scan/connect event types, statistics/config structures, per-interface HIF driver state, and public HIF APIs used by cfg80211 and netdev code.

## Important APIs/data structures
- Mode constants include idle, AP, station, P2P GO, and P2P client.
- `enum host_if_state` models idle, scanning, connecting, waiting for response, connected, P2P listen, and external auth.
- `struct rf_info`, `struct cfg_param_attr`, `struct wilc_rcvd_net_info`, `struct wilc_user_scan_req`, `struct wilc_conn_info`, `struct wilc_remain_ch`, and `struct host_if_drv` define HIF state and callback payloads.
- Function prototypes cover security keys, PMKID, MAC address, join/disconnect, scan, configuration, init/deinit, AP station/beacon operations, remain-on-channel, frame registration, tx power, WoWLAN, external auth, and firmware event receivers.

## Control flow
The header itself has no runtime flow, but it defines callback-based flow: cfg80211 starts operations through HIF APIs, firmware events later call scan/connect callbacks stored in `host_if_drv`, and timers stored in `host_if_drv` drive timeout paths.

## Dependencies
It includes Linux IEEE 802.11 definitions and local `wlan_if.h` for firmware constants. It forward-declares WILC private/VIF/core structures used by API prototypes.

## Integration points
This is the contract between `cfg80211.c`, `hif.c`, and `netdev.c`. It also exposes firmware event entry points used by lower WLAN receive/event code.

## Risks
State enum values and mode constants are firmware-facing in several commands. Timer and callback fields in `host_if_drv` require clear ownership by HIF init/deinit. Changing prototypes affects multiple common and bus-linked objects.

## Test/build signals
Build signals include all WILC common objects compiling against the same HIF declarations. Runtime signals include correct transitions through scan, connect, connected, disconnect, P2P listen, and external-auth states.
