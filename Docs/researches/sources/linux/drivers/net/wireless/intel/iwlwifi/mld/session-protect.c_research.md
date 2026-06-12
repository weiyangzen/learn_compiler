# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/session-protect.c

## Purpose
`session-protect.c` implements firmware session-protection requests for periods where the driver needs guaranteed medium presence, mainly association frame exchange and TDLS discovery. It manages add/remove commands and updates per-vif protection state from firmware notifications.

## Important APIs/Data Structures
The exported APIs are `iwl_mld_handle_session_prot_notif()`, `iwl_mld_schedule_session_protection()`, `iwl_mld_start_session_protection()`, and `iwl_mld_cancel_session_protection()`. The main state is `struct iwl_mld_session_protect` in the MLD vif, containing `end_jiffies`, `duration`, and `session_requested`. Internal `struct iwl_mld_session_start_data` carries notification-wait context for the synchronous start helper.

## Control Flow
Scheduling resolves the target link, checks whether an existing active session already covers `min_duration`, sends `SESSION_PROTECTION_CMD` with `FW_CTXT_ACTION_ADD`, and marks the request pending until notification. The synchronous start path registers a notification wait for `SESSION_PROTECTION_NOTIF`, schedules protection, waits up to the caller timeout, and returns success only when the matching link reports a start. Cancellation checks whether a session is active or requested, sends `FW_CTXT_ACTION_REMOVE`, and clears local state. Notification handling maps firmware link ID to bss/link/vif, then clears state on failure/end or records an active end time on start.

## Dependencies
The file depends on `session-protect.h`, firmware `time-event` and `context` APIs, `iface.h` for MLD vif/link access, mac80211 VIF/link structures, the global notification wait mechanism, and wiphy locking.

## Integration Points
Association and TDLS paths can use this module before firmware association state provides normal medium scheduling. It integrates with the firmware MAC configuration group and with per-vif session state used to avoid redundant protection windows.

## Risks
The code warns that session protection is not allowed with more than one active link, so MLO multi-link association paths must avoid violating that assumption. Timing conversion through TU/jiffies can underflow to zero, handled by forcing active `end_jiffies` to `1`. A missing or stale link mapping causes notifications to be ignored.

## Test/Build Signals
There is no listed KUnit suite for session protection. Build signals are successful compilation against `SESSION_PROTECTION_CMD`/`SESSION_PROTECTION_NOTIF` firmware APIs and lockdep coverage for wiphy-locked callers. Runtime signals are firmware notification matching and absence of association-time command errors.
