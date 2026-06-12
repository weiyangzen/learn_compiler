# Research: sources/linux/drivers/bus/mhi/host/pm.c

## Purpose
`pm.c` implements the MHI host power and state machine. It validates legal PM transitions, reacts to device-ready and execution-environment events, coordinates mission-mode entry, suspend/resume, wake-doorbell assertions, shutdown, and system-error handling, and serializes all of that through a transition workqueue and shared wait queue.

## Important APIs/Data Structures
- Transition legality is encoded in `dev_state_transitions[]` and enforced by `mhi_tryset_pm_state()`.
- Core state-manipulation functions are `mhi_ready_state_transition()`, `mhi_pm_m0_transition()`, `mhi_pm_m1_transition()`, `mhi_pm_m3_transition()`, `mhi_pm_suspend()`, `mhi_pm_resume()`, `mhi_async_power_up()`, `mhi_sync_power_up()`, `mhi_power_down()`, and `mhi_force_rddm_mode()`.
- Asynchronous sequencing uses `mhi_queue_state_transition()`, `mhi_pm_st_worker()`, `struct state_transition`, and transition enums like `DEV_ST_TRANSITION_PBL`, `READY`, `MISSION_MODE`, `SYS_ERR`, and `DISABLE`.
- Error and teardown helpers include `mhi_pm_sys_err_handler()`, `mhi_pm_sys_error_transition()`, and `mhi_pm_disable_transition()`.
- Wake management uses `mhi_assert_dev_wake()`, `mhi_deassert_dev_wake()`, `mhi_toggle_dev_wake()`, and `mhi_trigger_resume()`.

## Control Flow
- Power-on begins with `mhi_async_power_up()`: install default wake callbacks if the transport did not provide them, program BHI interrupt routing, validate the current execution environment, enable IRQs, and queue either a PBL or READY transition.
- The transition worker `mhi_pm_st_worker()` drains queued `state_transition` objects and dispatches firmware loading, READY handling, mission-mode entry, flash-programmer entry, SYS_ERR processing, or disable flows.
- `mhi_ready_state_transition()` waits for RESET to clear and READY to assert, moves PM state to `POR`, programs MMIO/context addresses, seeds software event rings, and commands the endpoint into `M0`.
- `mhi_pm_m0_transition()` marks the controller active, rings pending event/cmd/channel doorbells, and wakes anyone blocked on `state_event`; `mhi_pm_m1_transition()` and `mhi_pm_m3_transition()` handle the low-power side of the device state machine.
- System suspend asks `mhi_pm_suspend()` to drive `M3_ENTER` and then `M3`, notifying any low-power-aware channels. Resume does the inverse through `__mhi_pm_resume()`, waiting for `M0` or `M2`.
- System errors and shutdown funnel through dedicated cleanup code that kills event tasklets, destroys MHI child devices when needed, resets context ring pointers, updates PM state to `DISABLE` or loops back to `POR`, and wakes blocked waiters.

## Dependencies
- Depends on `internal.h` state definitions, `main.c` register helpers, and controller callbacks for runtime PM, wake signaling, status notifications, firmware download, and optional RDDM support.
- Uses Linux workqueues, wait queues, IRQ-safe locks, atomic counters, and device-model wakeup support.

## Integration Points
- `main.c` and IRQ paths call into this file whenever control events indicate MHI state changes, EE changes, or system errors.
- Transport drivers call the exported PM entry points here from runtime suspend/resume, system sleep, controller bring-up, and crash-recovery paths.
- Client drivers observe the effects indirectly through wakeups, `MHI_CB_*` status callbacks, low-power notifications on channels in `lpm_chans`, and EE-related device recreation.

## Risks
- The code relies on precise PM-state legality checks plus multiple lock domains (`pm_mutex`, `pm_lock`, channel locks, wake spinlock). Any ordering bug can deadlock or allow an illegal transition to proceed.
- Several shutdown and SYS_ERR branches intentionally drop locks to wait for in-flight work, then reacquire them and reset shared state. That pattern is easy to break if new state is added without matching unwind logic.
- Wake/reference accounting is delicate. `dev_wake`, `pending_pkts`, runtime PM refs, and `wake_set` must stay consistent or the endpoint can stick in low power, stay permanently awake, or miss resume triggers.

## Test/Build Signals
- Tracepoints `trace_mhi_tryset_pm_state` and `trace_mhi_pm_st_transition` are key observability hooks for validating legal transitions and worker behavior.
- Runtime logs such as `Device in READY State`, `Processing Mission Mode transition`, `Unable to transition to M3 state`, or `Failed to transition ...` pinpoint broken sequencing quickly.
- Good coverage includes boot via PBL and direct READY paths, suspend/resume into `M3`, forced RDDM, SYS_ERR handling with and without RDDM support, and power-down paths that preserve or destroy child devices appropriately.
