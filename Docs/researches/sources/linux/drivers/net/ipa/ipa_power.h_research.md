# Research: sources/linux/drivers/net/ipa/ipa_power.h

## Purpose
`ipa_power.h` exposes IPA power-management services: platform PM operations, core clock rate lookup, retention control, and power object init/exit.

## Important APIs/Data Structures
The header declares opaque `struct ipa_power`, `struct ipa`, `struct device`, and `struct ipa_power_data`. Exports are `ipa_pm_ops`, `ipa_core_clock_rate()`, `ipa_power_retention()`, `ipa_power_init()`, and `ipa_power_exit()`.

## Control Flow
The main driver initializes power after interrupt allocation and before IPA allocation completes, then uses runtime PM around hardware config/setup. PM core invokes `ipa_pm_ops` for runtime and system suspend/resume. Timer encoding code can query the configured clock rate.

## Dependencies
The header includes Linux types only. Implementation depends on clocks, interconnects, runtime PM, system PM, QMP, endpoint, GSI, and interrupt code.

## Integration Points
`ipa_main.c` owns lifecycle and platform driver PM hookup. `ipa_endpoint.c` depends on clock rate for HOLB timer encoding. Other IPA subsystems can request retention around power collapse.

## Risks
Callers must treat `struct ipa_power` as opaque and avoid assuming runtime PM state. `ipa_core_clock_rate()` returns zero if power is absent, so users must be robust to early/failed init.

## Test/Build Signals
Compile signals verify `dev_pm_ops` and function prototypes. Runtime signals include successful PM transitions, stable endpoint resume, and correct timer behavior tied to core clock rate.
