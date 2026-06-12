# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/time-event.h

## Purpose
`time-event.h` documents and declares the MVM time-event/session-protection interface. It explains firmware time events as a channel-presence mechanism and exposes helper APIs for association protection, remain-on-channel, CSA absence periods, notification handling, and time-event cleanup.

## Important APIs/data structures
- Defines session-protection timing constants `IWL_MVM_TE_SESSION_PROTECTION_MAX_TIME_MS` and `IWL_MVM_TE_SESSION_PROTECTION_MIN_TIME_MS`.
- Declares session APIs: `iwl_mvm_protect_session()`, `iwl_mvm_stop_session_protection()`, and `iwl_mvm_schedule_session_protection()`.
- Declares notification handlers: `iwl_mvm_rx_time_event_notif()`, `iwl_mvm_rx_roc_notif()`, and `iwl_mvm_rx_session_protect_notif()`.
- Declares ROC APIs: `iwl_mvm_start_p2p_roc()`, `iwl_mvm_stop_roc()`, `iwl_mvm_cleanup_roc_te()`, and `iwl_mvm_roc_done_wk()`.
- Declares cleanup/removal APIs: `iwl_mvm_remove_time_event()` and `iwl_mvm_te_clear_data()`.
- Declares CSA APIs: `iwl_mvm_schedule_csa_period()` and `iwl_mvm_remove_csa_period()`.
- Inline `iwl_mvm_te_scheduled()` checks whether firmware assigned a time-event UID.

## Control flow
- The header describes the firmware contract: driver sends a time-event command, firmware responds with a unique ID, and firmware later sends start/end notifications.
- Driver-facing users request protection or ROC through the declared APIs rather than constructing firmware commands directly.
- Notification handlers declared here are the ingress points used by RX dispatch to update local time-event state.
- Cleanup APIs allow restart/interface-removal paths to clear or remove outstanding time events.

## Dependencies
- Includes `fw-api.h` for firmware event constants and `mvm.h` for MVM/VIF/time-event data structures.
- Uses mac80211 VIF and ROC types through included MVM definitions.

## Integration points
- Included by TDLS discovery code, association/session-protection paths, ROC code, CSA code, and firmware notification dispatch.
- `iwl_mvm_te_scheduled()` is a lightweight helper for code that needs to know if a firmware UID exists.

## Risks
- The header exposes both legacy time-event and newer session-protection APIs; callers must choose the path consistent with firmware capability checks in implementation code.
- The declared functions assume specific locking in implementation, especially `mvm->mutex` and `time_event_lock`; callers must follow documented expectations from `time-event.c`.
- Time-event data is reused for session-protection configuration IDs in newer firmware paths, so callers should not interpret `id` uniformly across all capabilities.

## Test/build signals
- Build coverage comes from all modules that include this interface.
- Runtime validation is indirect through association protection, ROC, CSA, and session-protection firmware notifications.
