# Research: sources/linux/drivers/devfreq/governor_simpleondemand.c

## Purpose
`governor_simpleondemand.c` implements the default load-based polling governor used by many devfreq devices. It scales frequency from measured busy/total time using configurable thresholds and basic hysteresis.

## Important APIs/data structures
- Tuning defaults:
  - `DFSO_UPTHRESHOLD = 90`
  - `DFSO_DOWNDIFFERENTIAL = 5`
- `struct devfreq_simple_ondemand_data`: consumed through `df->data` for per-device threshold overrides.
- Main callbacks:
  - `devfreq_simple_ondemand_func()`
  - `devfreq_simple_ondemand_handler()`
- Governor object exposes `DEVFREQ_GOV_ATTR_POLLING_INTERVAL | DEVFREQ_GOV_ATTR_TIMER`.

## Control flow
- `devfreq_simple_ondemand_func()` first calls `devfreq_update_stats()` to populate `df->last_status`.
- It applies optional per-device threshold overrides, validates them, and then chooses among several fast paths:
  - if `total_time == 0`, request max
  - if load is above `upthreshold`, request max
  - if current frequency is unknown, request max
  - if load is within the hysteresis band, keep current frequency
  - otherwise compute a proportional target from `busy_time * current_frequency / total_time`
- Large counters are right-shifted to avoid overflow before percentage math.
- The event handler starts/stops/suspends/resumes devfreq polling and handles interval updates through core helper functions.

## Dependencies
- Devfreq core, governor API, 64-bit division helpers, and `devfreq_update_stats()` support from the core.

## Integration points
- Frequently used by bus and memory drivers that implement `get_dev_status()`.
- Exposes governor-specific sysfs knobs for polling interval and timer mode via core attribute visibility.

## Risks
- The computed proportional target is intentionally simple and can oscillate if device-specific status reporting is noisy.
- Threshold validation only happens at runtime; bad driver-supplied tuning returns `-EINVAL`.
- Accuracy depends on the semantics of `busy_time`, `total_time`, and `current_frequency` provided by each device.

## Test/build signals
- Registered at `subsys_initcall` and removable as a module.
- Runtime validation should show periodic monitor activity and responsive scaling when `busy_time / total_time` crosses threshold bands.
