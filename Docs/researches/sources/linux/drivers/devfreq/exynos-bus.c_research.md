# Research: sources/linux/drivers/devfreq/exynos-bus.c

## Purpose
`exynos-bus.c` is a generic Exynos bus-frequency scaling driver built on devfreq. It supports two operating modes: an active parent device that measures bus utilization via devfreq-event counters and runs simple-ondemand, or a passive child device that tracks another devfreq instance.

## Important APIs/data structures
- `struct exynos_bus`: holds the device, optional interconnect child device, devfreq handle, array of event devices, clock, OPP regulator token, current frequency, and saturation ratio.
- Device callbacks:
  - `exynos_bus_target()`
  - `exynos_bus_get_dev_status()`
  - `exynos_bus_exit()` / `exynos_bus_passive_exit()`
- Setup helpers:
  - `exynos_bus_parent_parse_of()`
  - `exynos_bus_parse_of()`
  - `exynos_bus_profile_init()`
  - `exynos_bus_profile_init_passive()`
- Macro-generated helpers fan out `enable_edev`, `disable_edev`, and `set_event` across all attached event devices.

## Control flow
- Probe allocates state and profile storage, then decides mode by checking whether a `devfreq` phandle exists.
- Active mode:
  - loads regulators and OPP table
  - resolves `devfreq-events` phandles
  - reads optional `exynos,saturation-ratio`
  - creates a devfreq device using `DEVFREQ_GOV_SIMPLE_ONDEMAND`
  - registers an OPP notifier
  - enables event devices and starts measurement
- Passive mode:
  - resolves a parent devfreq via `devfreq_get_devfreq_by_phandle()`
  - creates a child devfreq instance using `DEVFREQ_GOV_PASSIVE`
- `exynos_bus_get_dev_status()` reads all event devices, keeps the highest observed load pair, converts `load_count` into `busy_time` using `ratio`, and restarts measurement by calling `set_event()` again.
- `exynos_bus_target()` chooses an OPP with `devfreq_recommended_opp()` and applies it through `dev_pm_opp_set_rate()`.
- Probe optionally spawns an `exynos-generic-icc` child platform device if interconnect cells are present.

## Dependencies
- Devfreq core, devfreq-event core, PM OPP, clock API, regulator API, DT phandles, platform devices, and optional interconnect child-driver infrastructure.

## Integration points
- Uses Exynos PPMU/NoCP event providers through `devfreq-events`.
- Can act as a passive follower of another devfreq device through a `devfreq` phandle.
- Exposes bus frequency changes to OPP and interconnect subsystems.

## Risks
- Active-mode status uses the maximum load among event devices rather than an aggregate, which biases decisions toward the busiest path.
- Probe-mode branching depends entirely on DT shape; accidental presence or absence of the `devfreq` phandle changes behavior significantly.
- Suspend/resume only toggles event devices; failures there can leave monitoring disabled while the devfreq instance remains registered.

## Test/build signals
- Successful probe logs a `new bus device registered` message with min/max frequencies.
- Health signals include successful event-device resolution, populated OPP tables, and working optional ICC child registration.
- `MODULE_SOFTDEP("pre: exynos_ppmu")` indicates a common expected provider dependency ordering.
