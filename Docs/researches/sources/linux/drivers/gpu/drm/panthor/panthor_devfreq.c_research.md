# Research: sources/linux/drivers/gpu/drm/panthor/panthor_devfreq.c

## Purpose
Implements GPU frequency scaling for Panthor using Linux devfreq, OPP, regulator, and thermal-cooling frameworks. It measures busy/idle time, feeds the simple-ondemand governor, changes OPP rates, and exposes current/max frequency to fdinfo via callers.

## Important APIs and Data Structures
`struct panthor_devfreq` stores the devfreq device, governor thresholds, accumulated busy and idle time, last update timestamp, last busy state, and a spinlock. Public functions are `panthor_devfreq_init()`, suspend/resume hooks, `panthor_devfreq_record_busy()`, `panthor_devfreq_record_idle()`, and `panthor_devfreq_get_freq()`. The devfreq profile provides `target`, `get_dev_status`, and `get_cur_freq` callbacks.

## Control Flow
Init creates or reuses an OPP table, configures the `mali` regulator through OPP when needed, enables optional `sram`, selects the current recommended OPP, stores the fastest OPP as `ptdev->fast_rate`, configures simple-ondemand thresholds, registers a devfreq device, and attempts thermal cooling registration. Busy/idle recorders update elapsed time under lock and switch state. `get_dev_status` snapshots current frequency, accumulates time since the last state change, reports total/busy time, and resets counters for the next governor interval.

## Dependencies
Depends on `clk_get_rate()`, OPP helpers, regulator helpers, devfreq simple-ondemand, devfreq cooling, DRM managed allocation, and `struct panthor_device` clock and frequency fields.

## Integration Points
Called early from `panthor_device_init()` after clocks/power domains are available. `panthor_device_resume()` and suspend call resume/suspend hooks around clock state. Scheduler or power-management code is expected to call record-busy/idle when GPU work starts and stops. `panthor_drv.c` fdinfo reads current frequency through `panthor_devfreq_get_freq()`.

## Risks
Utilization accounting depends on correct external busy/idle notifications. `status->busy_time / (status->total_time / 100)` can be fragile if total time is extremely small, though polling normally provides nonzero time. OPP/regulator setup can defer probe or fail on incomplete device trees. The optional thermal cooling registration failure is logged but non-fatal.

## Test and Build Signals
Build requires `PM_DEVFREQ`, `DEVFREQ_GOV_SIMPLE_ONDEMAND`, OPP, and regulator APIs selected by Kconfig. Runtime signals include successful devfreq registration, visible frequency changes under load, valid `drm-curfreq-panthor` and `drm-maxfreq-panthor` fdinfo, and no suspend/resume warnings from `devfreq_suspend_device()` or `devfreq_resume_device()`.
