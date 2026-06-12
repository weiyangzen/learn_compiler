# Research: sources/linux/drivers/base/power/main.c

## Purpose
This file is the core driver-model state machine for system-wide power transitions. It maintains the device PM lists, prepares devices for suspend, runs suspend/late/noirq phases, mirrors them on resume, coordinates async ordering across parent/child and supplier/consumer dependencies, and finalizes the transition.

## Important APIs/Data Structures
- Global PM lists:
  `dpm_list`, `dpm_prepared_list`, `dpm_suspended_list`, `dpm_late_early_list`, `dpm_noirq_list`.
- Global coordination state:
  `dpm_list_mtx`, `async_wip_mtx`, `pm_transition`, `async_error`.
- Device-list management:
  `device_pm_sleep_init()`, `device_pm_add()`, `device_pm_remove()`, `device_pm_move_before()`, `device_pm_move_after()`, `device_pm_move_last()`.
- Suspend/resume entry points:
  `dpm_prepare()`, `dpm_suspend_start()`, `dpm_suspend()`, `dpm_suspend_late()`, `dpm_suspend_noirq()`, `dpm_suspend_end()`, `dpm_resume_noirq()`, `dpm_resume_early()`, `dpm_resume_start()`, `dpm_resume()`, `dpm_complete()`, `dpm_resume_end()`.
- Utility exports:
  `pm_hibernate_is_recovering()`, `device_pm_wait_for_dev()`, `dpm_for_each_dev()`, `device_pm_check_callbacks()`, `dev_pm_skip_suspend()`, `dev_pm_skip_resume()`.

## Control Flow
- Device registration path:
  `device_pm_add()` computes whether the device has PM callbacks, then appends it to `dpm_list`; `device_pm_remove()` removes it, disables wakeup, removes runtime PM, and updates callback bookkeeping.
- Prepare phase:
  `dpm_prepare()` waits for probing to settle, blocks new probing, pauses thermal PM, then runs `device_prepare()` over `dpm_list`, moving each successful device to `dpm_prepared_list`.
- `device_prepare()` blocks runtime suspend, optionally calls prepare callbacks in PM-domain/type/class/bus/driver order, computes `smart_suspend`, and may set `direct_complete` for runtime-suspended devices that can stay suspended across system suspend.
- Main suspend phase:
  `dpm_suspend()` walks `dpm_prepared_list` from leaves upward, starts async leaf work early, runs `device_suspend()`, and moves devices to `dpm_suspended_list`.
- `device_suspend()` waits for children/consumers, drains runtime PM, aborts on pending wakeups, handles direct-complete optimization, then invokes the main suspend callback in PM-domain/type/class/bus/driver order with a legacy bus fallback.
- Late and noirq phases:
  `dpm_suspend_late()` and `dpm_suspend_noirq()` repeat the same structural pattern on their respective lists, disabling runtime PM in the late phase and disabling device IRQ handling around the noirq phase.
- Resume path:
  `dpm_resume_noirq()`, `dpm_resume_early()`, and `dpm_resume()` traverse the lists in the opposite direction, again using dependency-aware async scheduling but now waiting for superiors before resuming a device.
- Complete phase:
  `dpm_complete()` walks `dpm_prepared_list` backward, clears `is_prepared`, calls any `complete()` callback, restores runtime PM blocking state, resumes thermal control, and re-enables probing.
- Error handling:
  each phase records `async_error`, remembers the failed device/step, and runs the appropriate partial-resume recovery sequence.

## Dependencies
- Generic PM model objects in `struct device::power`, runtime PM, wake IRQ management, suspend tracing, async execution, device links, thermal, cpufreq, devfreq, and optional DPM watchdog support.
- PM callbacks may come from PM domains, device types, classes, buses, drivers, or legacy bus hooks.
- `power.h` provides the surrounding declarations and helper inline functions.

## Integration Points
- This file is the nexus between the driver core and every subsystem participating in system suspend or hibernate.
- Device links are treated as PM dependencies alongside the physical parent/child tree, affecting ordering and wakeup propagation.
- `device_pm_check_callbacks()` updates `no_pm_callbacks` whenever bus/class/type/domain/driver assignments change.
- Runtime PM and system PM are tightly coupled:
  prepare blocks runtime suspend, late suspend disables runtime PM, resume re-enables it, and direct-complete optimizes around runtime-suspended devices.

## Risks
- The file’s correctness depends on precise list movement between phases; a broken list transition would corrupt the entire suspend/resume pipeline.
- Async processing is deliberately intertwined with dependency waits and completion objects; races here are subtle and high impact.
- `direct_complete` and `smart_suspend` are powerful optimizations but easy to invalidate if a device, parent, or supplier’s runtime-PM assumptions change.
- Error recovery is phase-specific and asymmetric; small callback-order changes can create regressions that only appear under failure injection or wakeup races.
- The watchdog path can escalate from warnings to panic, so long-running callbacks are operationally significant.

## Test/Build Signals
- The strongest signals are full suspend/resume and hibernate cycles with mixed parent/child and supplier/consumer dependencies.
- Important focused tests include:
  direct-complete devices, smart-suspend eligibility, async suspend/resume ordering, pending wakeup aborts, runtime-PM-interaction edge cases, and failure recovery in main/late/noirq phases.
- Tracepoints (`trace/events/power.h`), PM timing logs, failed-step recording, and the optional DPM watchdog provide built-in observability for diagnosing regressions.
