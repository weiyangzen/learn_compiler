# Research: sources/linux/drivers/soc/samsung/exynos4-pmu.c

## Purpose
Provides Exynos4210, Exynos4212, and Exynos4412 PMU low-power register tables for the Exynos PMU core.

## Important APIs/Data Structures
- `exynos4210_pmu_config[]` contains AFTR/LPA/SLEEP values for Exynos4210 PMU registers.
- `exynos4x12_pmu_config[]` contains the broader Exynos4212/4412 table.
- `exynos4412_pmu_config[]` adds core2/core3 low-power entries for the quad-core variant.
- Exported data objects are `exynos4210_pmu_data`, `exynos4212_pmu_data`, and `exynos4412_pmu_data`.

## Control Flow
The PMU core selects the relevant data object from OF match data. During `exynos_sys_powerdown_conf()`, it writes the base table and, for Exynos4412, the extra core2/core3 table until `PMU_TABLE_END`. No local callbacks are defined in this file.

## Dependencies
Depends on Exynos PMU register definitions, `struct exynos_pmu_conf`, and the PMU core's table-walk logic.

## Integration Points
Used by PMU compatibles `samsung,exynos4210-pmu`, `samsung,exynos4212-pmu`, and `samsung,exynos4412-pmu` when ARM PMU data is built.

## Risks
Table values directly control clocks, resets, memory retention, pads, and power domains during low-power states. The Exynos4412 extra table must be paired with the Exynos4x12 base table for all four cores.

## Test/Build Signals
Build with `CONFIG_EXYNOS_PMU_ARM_DRIVERS`. Runtime validation is stable AFTR/LPA/SLEEP on Exynos4 boards and correct handling of dual-core versus quad-core variants.
