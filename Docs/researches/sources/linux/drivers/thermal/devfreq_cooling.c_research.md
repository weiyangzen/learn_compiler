# Research: sources/linux/drivers/thermal/devfreq_cooling.c

## Purpose
This file implements thermal cooling devices for devfreq-managed devices. It throttles device frequency with PM QoS limits and can provide power-aware callbacks for the power allocator governor.

## Important APIs/Data Structures
`struct devfreq_cooling_device` stores the thermal cooling device, devfreq pointer, current state, frequency table, optional power callbacks, PM QoS max-frequency request, and optional Energy Model domain. Exported APIs include `of_devfreq_cooling_register_power()`, `of_devfreq_cooling_register()`, `devfreq_cooling_register()`, `devfreq_cooling_em_register()`, and `devfreq_cooling_unregister()`.

## Control Flow
Registration allocates state, wires standard cooling callbacks, discovers a real Energy Model if present, builds a frequency table, installs a `DEV_PM_QOS_MAX_FREQUENCY` request, and registers the cooling device. Setting a state updates max frequency via PM QoS. Power callbacks read devfreq status, normalize busy/total time, estimate dynamic power from EM or supplied power ops, and convert between requested power and states.

## Dependencies
It depends on devfreq, OPP/PM QoS, Energy Model, thermal cooling APIs, exported symbols, and thermal tracepoints.

## Integration Points
Device drivers register their devfreq instances as thermal cooling devices, often through device-tree cooling maps. Power allocator uses its power callbacks when an EM or custom `devfreq_cooling_power` is present.

## Risks
The file states that OPP changes after registration are not tracked. Missing or artificial EM limits power-aware behavior. Incorrect devfreq status reporting can badly skew power estimates.

## Test/Build Signals
Build with devfreq and thermal cooling support, plus EM for power paths. Runtime signals include a `devfreq-*` cooling device, PM QoS max-frequency changes as state changes, and expected power tracepoints under IPA/power allocator.
