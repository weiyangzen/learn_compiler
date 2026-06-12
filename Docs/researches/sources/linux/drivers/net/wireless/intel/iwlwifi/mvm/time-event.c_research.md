# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/time-event.c

## Purpose
`time-event.c` implements firmware time-event, session-protection, remain-on-channel, and CSA absence-period control for iwlwifi MVM. It schedules channel-presence windows, tracks firmware UIDs, handles start/end notifications, cleans up ROC state and queues, and bridges firmware events to mac80211 callbacks.

## Important APIs/data structures
- Public APIs include `iwl_mvm_te_clear_data()`, `iwl_mvm_roc_done_wk()`, `iwl_mvm_rx_roc_notif()`, `iwl_mvm_rx_time_event_notif()`, `iwl_mvm_protect_session()`, `iwl_mvm_remove_time_event()`, `iwl_mvm_stop_session_protection()`, `iwl_mvm_rx_session_protect_notif()`, `iwl_mvm_roc_duration_and_delay()`, `iwl_mvm_roc_add_cmd()`, `iwl_mvm_start_p2p_roc()`, `iwl_mvm_cleanup_roc_te()`, `iwl_mvm_stop_roc()`, `iwl_mvm_remove_csa_period()`, `iwl_mvm_schedule_csa_period()`, and `iwl_mvm_schedule_session_protection()`.
- Time-event state lives in `struct iwl_mvm_time_event_data`, stored per VIF and in MVM lists (`time_event_list`, `aux_roc_te_list`) protected by `time_event_lock`.
- Firmware command/notification structures include `iwl_time_event_cmd`, `iwl_time_event_resp`, `iwl_time_event_notif`, `iwl_roc_req`, `iwl_roc_notif`, `iwl_hs20_roc_req`, `iwl_session_prot_cmd`, and `iwl_session_prot_notif`.
- Status bits `IWL_MVM_STATUS_ROC_P2P_RUNNING` and `IWL_MVM_STATUS_ROC_AUX_RUNNING` gate TX cleanup after ROC completion/cancel.

## Control flow
- Time-event add flow initializes driver time-event data, adds it to the list under `time_event_lock`, registers a notification wait for the command response, sends `TIME_EVENT_CMD`, and records the firmware UID from the RX-side response callback.
- Time-event notifications are matched by UID. Start notifications mark the event running, compute expected end time, and notify mac80211 readiness for P2P ROC or handle CSA start. End notifications expire ROC, check association/session failures for station VIFs, and clear local event data.
- Session protection can use either legacy `TIME_EVENT_CMD` or the newer `SESSION_PROTECTION_CMD`. The newer path reuses `time_event_data.id` for configuration ID, updates running/end state from `SESSION_PROTECTION_NOTIF`, and can optionally wait for the start notification.
- ROC cleanup is deliberately deferred through `roc_done_wk` so TX paths can be synchronized, off-channel queues flushed, and temporary P2P/AUX stations or bindings removed after firmware indicates completion or cancellation.
- ROC start chooses between P2P time events, session protection, AUX/Hotspot ROC, or `ROC_CMD` depending on firmware capabilities and interface type. Duration/delay are adjusted around DTIM intervals to avoid excessive off-channel absence.
- Removal flow clears local state under the time-event lock, decides whether a firmware removal command is still needed, and sends the appropriate TIME_EVENT, HOT_SPOT, ROC, or SESSION_PROTECTION removal command.
- CSA scheduling replaces association protection if needed, sends a channel-switch absence time event, and handles AP/client completion on start notification.

## Dependencies
- Depends on firmware notification-wait infrastructure, iwlwifi transport/firmware APIs, mac80211 ROC/CSA callbacks, RCU VIF lookup, workqueues, spinlocks, mutexes, and jiffies/TU conversion helpers.
- Uses station/internal-station helpers for P2P/AUX ROC cleanup, including broadcast and AUX station removal.
- Uses firmware capability/version checks for session protection, P2P-over-AUX, ROC command versions, and link-ID behavior.

## Integration points
- Called by mac80211 ROC, association/session-protection, TDLS discovery, CSA, and interface-removal flows.
- Firmware RX dispatch invokes `iwl_mvm_rx_time_event_notif()`, `iwl_mvm_rx_roc_notif()`, and `iwl_mvm_rx_session_protect_notif()`.
- TX path observes ROC status bits; cleanup synchronizes with TX and flushes relevant stations so off-channel frames are not carried into later events.
- CSA client flow integrates with `sta.c` through `iwl_mvm_csa_client_absent()`.

## Risks
- Firmware can deliver command responses and start/end notifications in tight order, so UID assignment must happen in the RX callback before notification matching.
- Local removal races with firmware end notifications; `__iwl_mvm_remove_time_event()` is responsible for clearing local state safely and avoiding unnecessary removal commands.
- `iwl_mvm_cleanup_roc()` unlocks `mvm->mutex` internally, making caller discipline unusual and easy to misuse.
- Multiple firmware command families implement similar channel-presence semantics; capability/version branching must remain consistent with firmware behavior.
- Association/session protection failure paths may trigger connection loss; incorrect status handling can cause spurious disconnects or missed failures.

## Test/build signals
- Build signals cover firmware command layout changes, mac80211 callback availability, and capability/version branch compilation.
- Runtime signals include debug logs for add/remove/notification UID flow, ROC ready/expired callbacks, CSA completion, connection-loss triggers, and command send failures.
- Functional validation should include association protection, P2P ROC start/stop/expiration, AUX ROC, CSA periods, session-protection notifications, and cancellation before start.
