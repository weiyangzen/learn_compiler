# Research: sources/linux/drivers/net/ethernet/toshiba/ps3_gelic_wireless.c

## Purpose
- Implements the PS3 GELIC wireless companion netdev using Wireless Extensions, GELIC shared TX/RX services, and synchronous Eurus WLAN commands through PS3 LV1 net-control calls.
- Manages scan results, authentication/encryption configuration, WPA/WPA2 PSK setup, association/disassociation state, wireless events, and wireless netdev registration/removal.

## Important APIs/Data Structures
- `gelic_wl_wext_handler[]` maps WEXT commands for name, range, scan, auth, ESSID, encode/encodeext, AP, mode, nickname, and statistics.
- `struct gelic_wl_info` stores scan lists, workqueues, completions, security settings, association state, locks, channel info, WEP keys, WPA PSK, ESSID/BSSID, and wireless stats.
- `struct gelic_eurus_cmd` represents an asynchronous work item made synchronous by waiting for command-complete interrupts and command-result retrieval.
- `gelic_wl_driver_probe()` allocates/registers the wireless netdev when firmware/VLAN support is present, enables wireless interrupts, and hooks shared GELIC netdev operations.
- `gelic_wl_interrupt()` is called from the Ethernet interrupt handler to complete pending commands or queue event processing.

## Control Flow
- Userspace WEXT setters update `gelic_wl_info` under spinlock/mutex protection; ESSID/security/PSK configuration can schedule association work when requirements are satisfied.
- `gelic_eurus_sync_cmd()` queues a command worker, posts `GELIC_LV1_POST_WLAN_CMD`, waits for `GELIC_CARD_WLAN_COMMAND_COMPLETED`, fetches `GELIC_LV1_GET_WLAN_CMD_RESULT`, and returns status/result data to the caller.
- Scan requests call `GELIC_EURUS_CMD_START_SCAN`; the wireless event worker handles `SCAN_COMPLETED` by fetching scan results, updating a bounded BSS cache, and emitting `SIOCGIWSCAN`.
- Association work starts or reuses a scan, picks a best BSS by BSSID/ESSID/security match, posts common config, WEP or WPA config, sends `ASSOC`, waits up to four seconds for connected/WPA-connected events, then updates carrier and emits `SIOCGIWAP`.
- Disconnect, deauth, beacon-lost, stop, or remove paths disassociate, reset state, cancel/flush work, and free scan entries/workqueues.

## Dependencies
- Depends on `ps3_gelic_net.h` for shared card/port helpers, netdev operations, interrupt bits, and VLAN-backed TX/RX integration.
- Depends on `ps3_gelic_wireless.h` for Eurus command/event/config structures and wireless private state.
- Uses Wireless Extensions (`iw_handler`, `iw_range`, `iw_event`), IEEE 802.11 constants, Linux workqueues/completions, PS3 firmware version gates, DMA-accessible page buffers, and LV1 net-control calls.

## Integration Points
- Built only when the GELIC wireless configuration is enabled and invoked from `ps3_gelic_net.c` probe/remove/interrupt paths.
- Wireless netdev uses shared `gelic_net_xmit`, `gelic_net_set_multi`, `gelic_net_tx_timeout`, `gelic_net_poll_controller`, and `gelic_net_setup_netdev`; wireless-specific logic supplies open/stop, ethtool link, and WEXT handlers.
- Uses the card's wireless VLAN IDs to decide whether a wireless port exists; firmware older than 1.6 disables wireless, and firmware gates WPA2/precise IE behavior.
- Reports connection state through netdev carrier and WEXT `SIOCGIWAP`/`SIOCGIWSCAN` events consumed by legacy wireless tools and supplicants.

## Risks
- Command completion depends on interrupts remaining enabled even while both netdevs are down; disabling the shared mask at the wrong time can deadlock synchronous Eurus commands.
- Workqueue, completion, scan-lock, association-lock, and spinlock ordering is subtle, especially around stop/remove racing with scan or association work.
- Security mapping is limited to WEP/WPA/WPA2 PSK combinations and uses firmware-version fallbacks; missing or imprecise IE data can choose the wrong cipher.
- Scan result parsing trusts firmware-provided sizes enough to walk variable-length entries; invalid sizes or stale cache entries would affect BSS selection.
- WEXT is legacy, so behavior depends on older userspace ABI expectations rather than cfg80211/nl80211.

## Test/Build Signals
- Compile with `CONFIG_GELIC_WIRELESS` verifies the shared GELIC prototypes, WEXT handler table, and LV1 command structures.
- Probe success creates a `wlan%d` netdev and enables WLAN event/command-complete interrupts; early return is expected on old firmware or missing wireless VLAN IDs.
- Runtime signals include WEXT range output, scan events/results, RSSI statistics via `GET_RSSI_CFG`, successful association logs, carrier-on/off transitions, and supplicant-visible AP events.
- Failure signals include command issue/result failures, scan buffer allocation failures, no matching BSS, WEP key length errors, missing PSK, association timeout, and deauth/beacon-lost disconnect events.
