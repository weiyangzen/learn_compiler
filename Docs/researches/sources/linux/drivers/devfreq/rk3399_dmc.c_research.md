# Research: sources/linux/drivers/devfreq/rk3399_dmc.c

## Purpose
`rk3399_dmc.c` is the RK3399 DRAM controller devfreq driver. It combines devfreq-event bandwidth measurements with OPP-based voltage/frequency scaling and trusted-firmware SMC calls for DDR power-down/ODT tuning during frequency changes.

## Important APIs/data structures
- `struct rk3399_dmcfreq`: state for devfreq, ondemand tuning, DMC clock, regulator, event device, PMU regmap, and several DDR timing/threshold properties.
- Main callbacks:
  - `rk3399_dmcfreq_target()`
  - `rk3399_dmcfreq_get_dev_status()`
  - `rk3399_dmcfreq_get_cur_freq()`
- Setup helpers:
  - `rk3399_dmcfreq_of_props()`
  - `rk3399_dmcfreq_probe()`
- PM hooks:
  - `rk3399_dmcfreq_suspend()`
  - `rk3399_dmcfreq_resume()`

## Control flow
- Probe acquires the center regulator and DMC clock, resolves the linked devfreq-event provider, enables that event device, reads optional DT timing properties, optionally decodes DRAM type from the PMU GRF, and issues a firmware DRAM-init SMC call.
- It loads the OPP table, seeds ondemand thresholds, snapshots the current rate/voltage from the recommended OPP, and registers a devfreq device using `simple_ondemand`.
- `rk3399_dmcfreq_get_dev_status()` reads the event device and forwards raw `load_count`/`total_count` to the governor.
- `rk3399_dmcfreq_target()`:
  - resolves the target OPP
  - blocks Rockchip PM-domain transitions
  - computes power-down and self-refresh timing arguments from nanosecond DT properties and target DDR controller clock
  - optionally sends an SMC to configure ODT/power-down policy
  - raises voltage before upward frequency changes and lowers it after downward ones
  - programs the DMC clock and validates the final rate
  - unblocks PM domains

## Dependencies
- Devfreq core, devfreq-event core, PM OPP, regulator API, Rockchip trusted firmware SMC ABI, PMU syscon/regmap access, and Rockchip PM-domain helpers.

## Integration points
- Consumes a single `devfreq-events` phandle, expected to be a Rockchip DFI provider.
- Uses DT properties to tune low-power timing behavior and per-memory-type ODT disable thresholds.
- Registers an OPP notifier through `devm_devfreq_register_opp_notifier()`.

## Risks
- Frequency-change correctness depends on firmware cooperation plus matching DT timing data.
- The driver has multiple coupled state machines: event-device enablement, PM-domain blocking, regulator changes, and clock updates. Errors in one path can leave stale voltage or monitoring state behind.
- `rk3399_dmcfreq_of_props()` accumulates return values with bitwise-or style `ret |=`, which preserves “some property missing” but does not identify which one; it is treated as optional configuration anyway.

## Test/build signals
- Successful probe requires the event provider, OPP table, regulator, and DMC clock.
- Runtime signals include event-based ondemand scaling, correct suspend/resume enablement of the event device, and valid rate readback after target transitions.
