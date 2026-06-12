# Research: sources/linux/drivers/devfreq/governor_performance.c

## Purpose
This file implements the simplest devfreq governor: always request the highest available frequency.

## Important APIs/data structures
- `devfreq_performance_func()`: sets `*freq = DEVFREQ_MAX_FREQ`.
- `devfreq_performance_handler()`: on `DEVFREQ_GOV_START`, calls `update_devfreq()` under `devfreq->lock`.
- `struct devfreq_governor devfreq_performance`: exported under `DEVFREQ_GOV_PERFORMANCE`.

## Control flow
- The governor registers at `subsys_initcall`.
- When attached to a devfreq device, `DEVFREQ_GOV_START` triggers a one-time reevaluation so the device immediately moves to its maximum constrained OPP.
- There is no polling, load analysis, custom sysfs, or suspend-specific logic in this governor.
- On module exit, it unregisters via `devfreq_remove_governor()`.

## Dependencies
- Devfreq core and governor interfaces.
- Constraint handling still depends on core logic in `devfreq_update_target()` and `devfreq_recommended_opp()`.

## Integration points
- Suitable for devices that should stay at peak frequency within OPP/QoS bounds.
- Can be selected by drivers at registration time or through mutable governor switching from devfreq sysfs.

## Risks
- It unconditionally asks for max frequency, so power and thermal cost are pushed entirely onto OPP/QoS/cooling constraints.
- Behavior is simple but not necessarily safe for platforms expecting hardware-managed ramping or idling.

## Test/build signals
- Successful registration adds `performance` to `available_governors`.
- Runtime validation is straightforward: target frequency should resolve to the highest allowed OPP after governor start.
