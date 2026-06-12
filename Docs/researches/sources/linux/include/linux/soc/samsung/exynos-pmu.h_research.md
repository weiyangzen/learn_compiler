# Research: sources/linux/include/linux/soc/samsung/exynos-pmu.h

## Purpose
Declares Samsung Exynos PMU access helpers and system powerdown mode identifiers.

## Important APIs/Data Structures
`enum sys_powerdown` defines AFTR, LPA, sleep, and USBL2 sleep modes. `exynos_sys_powerdown_conf()` configures a powerdown mode. With `CONFIG_EXYNOS_PMU`, `exynos_get_pmu_regmap()` and `exynos_get_pmu_regmap_by_phandle()` return PMU regmaps; otherwise they return error pointers.

## Control Flow
Power-management code selects a system powerdown mode, obtains a PMU regmap, and programs PMU registers through implementation or regmap users.

## Dependencies
Depends on regmap, device-tree nodes, and `CONFIG_EXYNOS_PMU`.

## Integration Points
Samsung suspend/resume, PHY, clock, reset, and power drivers use PMU regmap access and system powerdown configuration.

## Risks
Powerdown mode selection changes global suspend behavior. Error-pointer stubs require checking. PMU register writes affect reset, wakeup, and retention system-wide.

## Test/Build Signals
Build signals include Exynos PMU enabled/disabled builds. Runtime signals include valid regmap lookup, suspend modes entering/exiting correctly, and phandle access resolving for clients.
