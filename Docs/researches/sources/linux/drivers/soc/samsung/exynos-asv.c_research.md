# Research: sources/linux/drivers/soc/samsung/exynos-asv.c

## Purpose
Implements Exynos Adaptive Supply Voltage initialization and CPU OPP voltage adjustment based on SoC-specific ASV tables and chip ID data.

## Important APIs/Data Structures
- `struct exynos_asv` stores chipid regmap, device, subsystem tables, selected group/table, flags, and voltage callback.
- `exynos_asv_init()` is called by the chipid driver with the ChipID regmap.
- `exynos_asv_update_cpu_opps()` adjusts one CPU OPP table using ASV subsystem data.
- `exynos_asv_update_opps()` walks possible CPUs and updates each unique OPP table once.

## Control Flow
Initialization reads the product ID and selects a SoC-specific ASV probe function; currently Exynos5800/5422 uses `exynos5422_asv_init`. It waits for CPU0 OPP availability, reads optional `samsung,asv-bin`, links subsystem back-pointers, runs the SoC probe, and updates CPU OPP voltages. Each OPP update finds an exact frequency, computes a new voltage through `opp_get_voltage`, adjusts the OPP if needed, and updates the energy model for changed CPU tables.

## Dependencies
Depends on ChipID regmap, CPU device lookup, OPP framework, energy model updates, OF compatibility checks, and SoC-specific `exynos5422-asv.h` helpers.

## Integration Points
Called from `exynos-chipid.c` after soc-device registration. It modifies CPU OPP tables used by cpufreq and energy-aware scheduling.

## Risks
If CPU OPPs are not ready, initialization defers. Unsupported product IDs simply return success with no ASV changes. Missing exact OPP frequencies are logged and skipped, which can leave some operating points unadjusted.

## Test/Build Signals
Build as part of `exynos_chipid`. Runtime signals include successful ASV probe on Exynos5800/5422, adjusted OPP debug messages, and updated EM data after voltage changes.
