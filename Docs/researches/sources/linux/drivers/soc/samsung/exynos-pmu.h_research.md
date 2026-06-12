# Research: sources/linux/drivers/soc/samsung/exynos-pmu.h

## Purpose
Defines internal Exynos PMU data structures and declarations shared by the PMU core and SoC-specific PMU data files.

## Important APIs/Data Structures
- `PMU_TABLE_END` marks the end of PMU config arrays.
- `struct exynos_pmu_conf` maps a PMU register offset to values for each `sys_powerdown` mode.
- `struct exynos_pmu_data` groups config tables, secure/cpuhp flags, init callbacks, powerdown callbacks, and secure regmap access tables.
- Extern declarations expose SoC-specific PMU data and raw PMU read/write helpers.
- Secure Tensor/GS helpers are declared for SMC-backed regmap operations.

## Control Flow
No runtime flow exists in the header. It defines the table format consumed by `exynos_sys_powerdown_conf()` and the callback contract used by the core probe.

## Dependencies
Depends on Exynos public PMU register and `enum sys_powerdown` definitions from included headers, plus regmap access-table types.

## Integration Points
Included by `exynos-pmu.c` and ARM SoC data files. The exported data symbols are referenced by the PMU OF match table.

## Risks
Config arrays must be terminated with `PMU_TABLE_END`; missing terminators would overrun in the core. The `val` array must match `NUM_SYS_POWERDOWN`, so enum changes require data review.

## Test/Build Signals
Compilation of PMU core with each SoC data file validates symbols and structure layout. Runtime correctness appears through successful system suspend/powerdown register programming.
