# Research: sources/linux/drivers/gpu/drm/lima/lima_devfreq.c

## Purpose
This file implements optional devfreq support for Lima, using GPU busy/idle accounting to drive core clock frequency selection and thermal cooling registration.

## Important APIs/Data Structures
`lima_devfreq_profile` supplies delayed polling, target, and status callbacks. `lima_devfreq_update_utilization`, `lima_devfreq_reset`, and `busy_count` track accumulated busy/idle time. Public functions initialize/finalize devfreq, record busy/idle transitions, and suspend/resume the devfreq device.

## Control Flow
Init exits early if `operating-points-v2` is absent. Otherwise it sets the OPP clock name and optional regulator, adds the OPP table, chooses an initial frequency, configures simple_ondemand thresholds, registers a devfreq device, and optionally registers a cooling device. Status polling locks state, updates utilization since the last poll, reports total/busy time and current clock rate, then resets counters. Busy/idle hooks update utilization and adjust `busy_count`.

## Dependencies
It depends on Linux clk, devfreq, devfreq cooling, OPP, device property APIs, and `lima_device` clock/devfreq fields.

## Integration Points
`lima_drv.c` calls init/fini during platform probe/remove. `lima_device.c` calls suspend/resume around runtime PM. Scheduler code records busy and idle around submitted GPU work.

## Risks
The debug percentage divides by `status->total_time / 100`, which can be problematic for very short intervals. Busy accounting warns if idle calls outnumber busy calls. Missing OPP data silently disables devfreq, so performance behavior depends on device tree.

## Test/Build Signals
Build needs `PM_DEVFREQ` and OPP helpers. Runtime signals include devfreq registration, changing `clk_gpu` rates under load, cooling device registration when supported, and clean runtime suspend/resume.
