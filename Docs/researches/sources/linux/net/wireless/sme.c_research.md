# Research: sources/linux/net/wireless/sme.c

## Purpose
`sme.c` implements cfg80211 station management entity behavior for connect, disconnect, roam, and port authorization handling. It supports both software SME, using driver auth/assoc/deauth operations, and driver SME event reporting through cfg80211/nl80211.

## Important APIs/Data Structures
- `struct cfg80211_conn` stores an in-progress software connect: copied `cfg80211_connect_params`, connection sub-state, selected BSSID, previous BSSID for reassociation fallback, copied IE pointer, and automatic auth-mode state.
- Public driver/user entry points include `cfg80211_connect()`, `cfg80211_disconnect()`, `cfg80211_connect_done()`, `cfg80211_roamed()`, `cfg80211_disconnected()`, `cfg80211_port_authorized()`, and their locked/internal `__cfg80211_*` counterparts.
- Software SME callbacks include `cfg80211_conn_work()`, `cfg80211_sme_scan_done()`, `cfg80211_sme_rx_auth()`, `cfg80211_sme_rx_assoc_resp()`, timeout handlers, and abandon/deauth/disassoc handlers.
- BSS ownership helpers include `cfg80211_wdev_release_link_bsses()` and internal `cfg80211_wdev_release_bsses()`.
- Event allocation uses `struct cfg80211_event` queued on `wdev->event_list` under `event_lock`, then processed by cfg80211 event work.

## Control Flow
- `cfg80211_connect()` validates current connection state, normalizes WEP/cipher/key data, copies SSID into `wdev->u.client`, applies HT/VHT capability masks, records cached keys, and either calls driver `rdev_connect()` or starts software SME with `cfg80211_sme_connect()`.
- Software SME allocates `wdev->conn`, copies parameters and IEs, injects extended capabilities if needed, selects automatic auth type when requested, and either immediately authenticates to an existing BSS or starts a scan with `cfg80211_conn_scan()`.
- `cfg80211_conn_work()` iterates wireless devices under the wiphy lock, skips inactive/connected devices, and calls `cfg80211_conn_do_work()`. That state machine performs scan retry, auth, assoc, deauth, timeout failure, and cleanup transitions.
- Scan completion enters `cfg80211_sme_scan_done()`, finds a matching BSS with cfg80211 scan cache lookup, and schedules auth work or failure work.
- Auth and assoc RX handlers advance or fail the software state. Auth can retry through open/shared/Network EAP when automatic auth is enabled. Assoc can fall back from reassoc to normal assoc when an AP rejects reassociation.
- Driver SME connection completion is queued by `cfg80211_connect_done()` and applied by `__cfg80211_connect_result()`, which sends nl80211/wext events, resolves/holds per-link BSSes, updates `wdev->links`, connected address, valid links, cached keys, country IE regulatory hints, and SSID fallback.
- Roaming follows a similar queued path: `cfg80211_roamed()` resolves missing BSSes, copies variable event data, and `__cfg80211_roamed()` replaces current link BSSes and emits notifications.
- Disconnect handling releases current BSS references, clears link/SSID/key/owner state, sends disconnect events, stops critical protocol if active, deletes keys, clears QoS map, schedules regulatory disconnect work, and schedules channel checks.
- `cfg80211_autodisconnect_wk()` handles owner socket teardown for station, AP, mesh, adhoc, and P2P interface roles.

## Dependencies
- Uses cfg80211 core types from `net/cfg80211.h`, nl80211 event helpers from `nl80211.h`, regulatory hints from `reg.h`, and driver operation wrappers from `rdev-ops.h`.
- Depends on scan/BSS APIs from `scan.c`, including `cfg80211_get_bss()`, `cfg80211_put_bss()`, `cfg80211_hold_bss()`, `cfg80211_unhold_bss()`, and BSS update for driver-supplied connect results.
- Uses kernel netdevice, rtnetlink, wireless extensions conditionals, workqueues, spin locks, and allocation APIs.

## Integration Points
- Called by nl80211 and WEXT compatibility code to initiate connect/disconnect.
- Called by drivers to report connect, roam, disconnect, and port authorization events.
- Feeds userspace via `nl80211_send_connect_result()`, `nl80211_send_roamed()`, `nl80211_send_disconnected()`, and `nl80211_send_port_authorized()`, with WEXT events when configured.
- Interacts with regulatory code by issuing country IE hints after connection and disconnect hints when all devices are idle.
- Tightly coupled to scan completion ordering: `scan.c` calls `cfg80211_sme_scan_done()` before broadcasting scan completion to userspace.

## Risks
- Event payloads contain many embedded variable-length pointers; allocation size and `next` pointer accounting must match every copied field.
- BSS references are consumed or held by several APIs. Incorrect ownership on failure paths can leak BSSes or free BSSes still installed as current links.
- MLO `valid_links` validation is strict but complex; missing AP MLD address, per-link address, or BSS pointers can leave partial state if error paths regress.
- Software SME state is asynchronous across scan completion, workqueues, auth/assoc RX, and timeouts; races are controlled by wiphy locking and must remain locked consistently.
- Disconnect cleanup spans keys, QoS, regulatory state, WEXT state, and channel checks, so partial changes can affect later connections.

## Test/Build Signals
- Built as part of cfg80211 core; WEXT event sections depend on `CONFIG_CFG80211_WEXT`.
- No direct KUnit file in the assigned set targets `sme.c`; indirect validation comes from cfg80211/mac80211 integration tests, driver connect/roam/disconnect flows, and nl80211 userspace behavior.
- Useful runtime signals include connect result/roam/disconnect nl80211 events, timeout reasons `NL80211_TIMEOUT_AUTH` and `NL80211_TIMEOUT_ASSOC`, WARN_ON checks for invalid interface types/link data, and regulatory disconnect behavior after all interfaces become idle.
