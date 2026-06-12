# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_devfreq.c

## Purpose
This file implements Panfrost GPU frequency scaling through Linux devfreq and OPP. It tracks GPU busy/idle time from job activity, chooses target OPPs, reads optional speed-bin data, registers a simple-on-demand governor, and exposes suspend/resume hooks for runtime PM.

## Important APIs/Data Structures
The central structure is `struct panfrost_devfreq` from the header, stored in `pfdev->pfdevfreq`. The file defines a `devfreq_dev_profile` with `target` and `get_dev_status` callbacks. Important APIs include `devfreq_recommended_opp()`, `dev_pm_opp_set_rate()`, `devm_pm_opp_set_regulators()`, `devm_pm_opp_of_add_table()`, `devm_devfreq_add_device()`, `devfreq_cooling_em_register()`, and `nvmem_cell_read_variable_le_u32()`.

## Control Flow
Initialization skips devfreq for GPUs with more than one supply, applies speed-bin hardware selection when present, registers OPP regulators and OPP table, initializes utilization accounting, sets the current recommended OPP, records the fastest OPP, configures simple-on-demand thresholds, adds the devfreq device, and optionally registers thermal cooling. Job submission calls `panfrost_devfreq_record_busy()`, and job completion/reset calls `panfrost_devfreq_record_idle()`. The governor periodically calls `get_dev_status()`, which snapshots busy/idle time and resets the accounting window.

## Dependencies
This file depends on clock, devfreq, OPP, thermal cooling, NVMEM, platform device, DRM logging, and `panfrost_device.h`. It expects `pfdev->clock`, `pfdev->comp`, and power resources to have been prepared by device initialization before devfreq setup runs.

## Integration Points
`panfrost_device_init()` calls `panfrost_devfreq_init()` before regulator fallback and hardware register mapping. Runtime PM calls `panfrost_devfreq_suspend()` and `panfrost_devfreq_resume()`. The job manager feeds utilization by recording busy and idle transitions. FD info in `panfrost_drv.c` reports `current_frequency` and `fast_rate`.

## Risks
Busy accounting relies on balanced busy/idle calls; reset paths explicitly correct counters to avoid a permanently busy device. `dev_dbg()` divides by `status->total_time / 100`, which assumes a nontrivial sampling interval. Multi-supply devices currently skip devfreq, so platforms with legacy multiple supplies lack DVFS. Speed-bin read failures other than absence are fatal to initialization.

## Test/Build Signals
Build signals include successful compilation with PM_OPP, DEVFREQ, NVMEM, and devfreq cooling helpers. Runtime signals include OPP table loading, current frequency updates in fdinfo, governor callbacks receiving nonzero utilization windows, clean suspend/resume without stale busy counts, and optional thermal cooling registration.
