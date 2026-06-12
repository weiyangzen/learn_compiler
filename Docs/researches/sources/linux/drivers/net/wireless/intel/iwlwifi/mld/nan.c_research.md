# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/nan.c

## Purpose
This file implements NAN support for the MLD driver: capability reporting, start/change/stop commands, auxiliary station setup, EMLSR blocking while NAN runs, and firmware NAN event delivery to cfg80211.

## Important APIs/Data Structures
- `iwl_mld_nan_supported()` checks firmware NAN sync capability.
- `iwl_mld_start_nan()`, `iwl_mld_nan_change_config()`, and `iwl_mld_stop_nan()` are mac80211-facing lifecycle operations.
- `iwl_mld_nan_config()` translates `struct cfg80211_nan_conf` into `struct iwl_nan_config_cmd`.
- `iwl_mld_handle_nan_cluster_notif()` and `iwl_mld_handle_nan_dw_end_notif()` forward firmware events to cfg80211.
- Cancellation callbacks return true because NAN async notifications are object-type scoped rather than id scoped.

## Control Flow
Starting NAN first blocks EMLSR globally for `IWL_MLD_EMLSR_BLOCKED_NAN`, adds the VIF auxiliary station, then sends an ADD NAN config command. Failure unwinds aux-sta setup and removes the EMLSR blocker. Configuration changes resend the full NAN command because firmware expects a complete configuration. Stopping NAN sends REMOVE, flushes aux-sta queues, removes the aux station, cancels pending NAN notifications, and unblocks EMLSR.

## Dependencies
The file depends on MLD command helpers, VIF private state, aux-sta helpers, EMLSR blocker APIs from `mlo.h`, cfg80211/mac80211 NAN structures, and firmware MAC configuration definitions. It uses `cfg80211_nan_cluster_joined()` and `cfg80211_next_nan_dw_notif()` for upper-layer reporting.

## Integration Points
Notification dispatch maps `NAN_JOINED_CLUSTER_NOTIF` and `NAN_DW_END_NOTIF` to these handlers. The MLO layer calls `iwl_mld_emlsr_check_nan_block()` to apply or remove EMLSR blocking based on `mld->nan_device_vif` state.

## Risks
NAN configuration copies variable-length extra attributes and vendor elements into one buffer; length accounting must stay exact. DW-end notification currently maps bands to fixed channels with TODOs, so channel reporting may be approximate. Lifecycle correctness depends on mac80211 preventing new frames before stop and on cancellation removing stale async notifications.

## Test/Build Signals
Build coverage validates firmware command struct layout and cfg80211 NAN APIs. Runtime debug/error messages provide signals for start/stop failures, invalid DW bands, and notifications arriving without a running NAN VIF.
