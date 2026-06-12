# Research: sources/linux/drivers/net/wireless/ath/ath6kl/recovery.c

## Purpose
`recovery.c` implements firmware error recovery and heartbeat monitoring. It schedules hardware restart work when firmware errors are reported and periodically sends WMI challenge requests to detect a nonresponsive target.

## Important APIs/Data Structures
- `ath6kl_recovery_init()` initializes `ar->fw_recovery`, including `recovery_work`, heartbeat timer, counters, and cleanup flag.
- `ath6kl_recovery_err_notify()` records an `enum ath6kl_fw_err` reason and queues recovery work when enabled.
- `ath6kl_recovery_hb_timer()` sends heartbeat challenge requests and counts missed responses.
- `ath6kl_recovery_hb_event()` clears pending heartbeat state when the firmware echoes the expected cookie.
- `ath6kl_recovery_cleanup()`, `ath6kl_recovery_suspend()`, and `ath6kl_recovery_resume()` coordinate recovery state with driver lifecycle and system power management.

## Control Flow
Initialization clears cleanup state and starts the heartbeat timer if `hb_poll` is configured. Each timer firing skips cleanup/recovery states, updates missed-response counters, reports `ATH6KL_FW_HB_RESP_FAILURE` after the threshold, or sends the next `ath6kl_wmi_get_challenge_resp_cmd()` and reschedules itself. Error notification sets the reason bit and queues `ath6kl_recovery_work()`, which marks recovery state, deletes the heartbeat timer, restarts hardware through `ath6kl_init_hw_restart()`, restores ON state, clears the control-endpoint-full flag and error reason, and restarts heartbeat polling.

## Dependencies
The file depends on `core.h` state/flag definitions, `cfg80211.h` restart integration through `ath6kl_init_hw_restart()`, WMI heartbeat challenge commands, kernel workqueues, timers, bit operations, and wait-free state flags.

## Integration Points
- `txrx.c` calls `ath6kl_recovery_err_notify()` when the WMI control endpoint is full.
- Heartbeat responses are delivered from WMI event handling into `ath6kl_recovery_hb_event()`.
- `init.c` provides `ath6kl_init_hw_restart()` for the actual restart sequence.
- Suspend/resume paths in transport/cfg80211 code call recovery suspend/resume helpers to avoid timer/work races.

## Risks
Recovery state is global to the device and uses timers plus workqueue scheduling, so cleanup and suspend must prevent queued work from restarting hardware during teardown. Heartbeat timeout behavior depends on WMI command delivery; repeated command failures only warn until misses exceed the threshold. `ath6kl_recovery_suspend()` processes pending errors synchronously and assumes the state is ON. Error reasons are stored in a bitset-like field and are cleared wholesale after recovery.

## Test/Build Signals
Build signals are availability of timer/workqueue and WMI challenge APIs. Runtime signals include heartbeat challenge traffic, matching heartbeat-cookie events clearing `hb_pending`, queued recovery after firmware assert or endpoint-full detection, and successful return to `ATH6KL_STATE_ON`. Failure signals include repeated heartbeat misses, warnings from failed challenge requests, recovery work running during cleanup, and failed stop/start debug logs from `ath6kl_init_hw_restart()`.
