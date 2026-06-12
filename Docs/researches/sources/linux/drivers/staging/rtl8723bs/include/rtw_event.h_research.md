# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_event.h

## Purpose
Defines firmware/driver event payload structures and callback table metadata for scan, join, station, WMM, and network queue events.

## Important APIs/Data Structures
Structures include `survey_event`, `surveydone_event`, `joinbss_event`, `stassoc_event`, `stadel_event`, `wmm_event`, `struct fwevent`, `struct event_node`, and `struct network_queue`. `GEN_EVT_CODE` builds event enum names. Constants include `C2HEVENT_SZ` and `NETWORK_QUEUE_SZ`.

## Control Flow
Firmware or command handling reports events with a code and payload. The event dispatch table maps code to callback. Scan results use `survey_event`; scan completion uses `surveydone_event`; joins and station add/delete events update MLME and AP state.

## Dependencies
Depends on `struct wlan_bssid_ex`, `struct wlan_network`, `struct adapter`, and fixed-width driver types.

## Integration Points
Used by `rtw_cmd.h` event private state and callbacks, MLME event handlers in `rtw_mlme.h`, and MLME extension event reports in `rtw_mlme_ext.h`.

## Risks
Event payload sizes must match callback expectations. `network_queue` uses volatile indices but no explicit lock in the structure. Firmware event ordering affects MLME state correctness.

## Test/Build Signals
Runtime signals include scan result delivery, scan-done events, join result callbacks, AP station add/delete events, and WMM update callbacks.
