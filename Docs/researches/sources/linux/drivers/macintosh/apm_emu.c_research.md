# Research: sources/linux/drivers/macintosh/apm_emu.c

## Purpose
`apm_emu.c` provides APM power-status emulation for PMU-based PowerMac systems. It bridges PMU battery/AC globals into the generic APM emulation hook.

## Important APIs/Data Structures
- `pmu_apm_get_power_status()` fills `struct apm_power_info`.
- `apm_get_power_status` is assigned at module init and cleared at exit if still owned by this module.
- It reads `pmu_power_flags`, `pmu_battery_count`, and `pmu_batteries[]`.
- Thresholds `APM_CRITICAL` and `APM_LOW` map battery percentage to APM status and flags.

## Control Flow
On init, the module installs the PMU-backed callback and logs initialization. The callback computes AC presence, averages percentages across present batteries, sums charge/current, infers charging and remaining time, and maps the result to APM fields. Exit removes the callback defensively.

## Dependencies
It depends on `linux/apm-emulation.h`, `linux/pmu.h`, and the PMU driver's exported battery state. Time estimates rely on PMU battery type flags and amperage conventions.

## Integration Points
The integration point is the global APM emulation callback used by APM compatibility consumers. It is not an ADB driver itself; it consumes the PMU state maintained by `via-pmu.c`.

## Risks
Battery fields are read without locking, so snapshots can be fuzzy while PMU updates are in flight. Percentage division assumes nonzero `max_charge` for present batteries. Time calculations use legacy scaling constants and may be approximate across battery generations.

## Test/Build Signals
Build requires APM emulation and PMU definitions. Runtime signals are APM clients reporting AC/battery status that tracks `/proc/pmu` battery state and module unload restoring `apm_get_power_status` to `NULL` only when appropriate.
