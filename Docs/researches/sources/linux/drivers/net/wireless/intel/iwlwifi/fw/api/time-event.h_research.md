# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/time-event.h

## Purpose

`time-event.h` defines firmware scheduling ABIs for time events, remain-on-channel operations, hotspot/P2P activities, and session protection. These commands reserve firmware/PHY airtime windows for association, scanning, P2P, TDLS, ROC, and similar activities that need predictable timing.

## Important APIs and Data Structures

- `iwl_time_event_type` enumerates event purposes for BSS, P2P device/client/GO, auxiliary activity, ROC, channel switch, TDLS, and dummy statistics.
- v1 and v2 constants define fragmentation, repetition, dependency, notification, placement, and absence policy encodings.
- `iwl_time_event_policy` combines notification bits, start-immediate behavior, dependency type, coexistence policy, placement, and presence/absence behavior.
- `iwl_time_event_cmd`, `iwl_time_event_resp`, and `iwl_time_event_notif` are the core add/remove/update command, response, and start/end/fragment notification structures.
- Hotspot ROC uses `iwl_hs20_roc_req_tail`, `iwl_hs20_roc_req`, `iwl_mvm_hot_spot`, and `iwl_hs20_roc_res`.
- Generic ROC uses `iwl_roc_activity`, `iwl_roc_req_v5`, `iwl_roc_req`, and `iwl_roc_notif`.
- Session protection uses `iwl_session_prot_conf_id`, `iwl_session_prot_cmd`, and `iwl_session_prot_notif`.

## Control Flow

For a time event, the host sends `iwl_time_event_cmd` with MAC id/color, action, event type, start time or dependency, max delay, interval, duration, repetition count, fragmentation limit, and policy. Firmware responds with status and a unique ID, then sends notifications for requested start/end or fragment transitions. ROC commands are specialized time events carrying channel info, station identity, activity type, node address, duration, interval, and repetitions. Session protection commands reserve airtime for association and P2P flows and produce start/end notifications keyed by MAC or link ID.

## Dependencies

The header includes `fw/api/phy-ctxt.h` for channel information. It references `iwl_ctxt_action`, MAC id/color encodings, station IDs, GP2 timestamps, TSF/TU timing units, and firmware command versions defined outside this file.

## Integration Points

Time events are central to mac80211 remain-on-channel, P2P listen/negotiation, association protection, channel switch flows, TDLS channel switching, scan/auxiliary activities, and firmware scheduler coordination. Unique IDs are used to correlate add/remove commands, responses, and notifications.

## Risks

Timing unit confusion is the dominant risk: fields mix GP2 timestamps, TU durations, seconds-like higher-level policy, intervals, and repetitions. Version differences between v1 and v2 fragmentation/repetition encodings can break scheduling if mixed. Removing or updating the wrong unique ID can cancel unrelated activity, while incorrect absence/coexistence policy can disrupt active links.

## Test and Build Signals

Build signals include consumers compiling with the correct command-version structures and channel-info dependency. Runtime validation should cover association protection, ROC start/end, P2P discovery and negotiation activities, remove/update paths, notification correlation by unique ID, fragmentation/repetition behavior, and failure status handling when firmware cannot schedule an event.
