# Research: sources/linux/drivers/soc/samsung/Makefile

## Purpose
Maps Samsung SoC Kconfig symbols to object files and composite driver objects.

## Important APIs/Data Structures
- `exynos_chipid-y` combines `exynos-chipid.o` and `exynos-asv.o`.
- `exynos_pmu-y` combines `exynos-pmu.o` and `gs101-pmu.o`.
- ARM PMU extensions build separate SoC data files for Exynos3250, Exynos4, Exynos5250, and Exynos5420.
- Other entries build USI, regulator coupler, and suspend CRC support.

## Control Flow
No runtime flow exists. Kbuild uses the object lists to compile and link selected Samsung support.

## Dependencies
Depends on Samsung Kconfig symbols and any source-level dependencies those selected objects require.

## Integration Points
This file is the build linkage point tying chip ID plus ASV into one module/object and PMU core plus GS101 data into another.

## Risks
Composite object membership matters: removing `exynos-asv.o` from `exynos_chipid-y` would break ASV initialization, and removing `gs101-pmu.o` would break the PMU match data reference.

## Test/Build Signals
Build with each `CONFIG_EXYNOS_*` option and confirm expected composite objects link without unresolved symbols.
