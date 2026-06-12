# Research: sources/linux/drivers/soc/samsung/exynos5250-pmu.c

## Purpose
Provides Exynos5250 PMU low-power register tables plus initialization and powerdown callbacks for watchdog reset and standby/counter option programming.

## Important APIs/Data Structures
- `exynos5250_pmu_config[]` maps Exynos5 PMU registers to AFTR, LPA, and SLEEP values.
- `exynos5_list_both_cnt_feed[]` lists option registers where both SC feedback and counter are enabled.
- `exynos5_list_disable_wfi_wfe[]` lists option registers where WFI/WFE standby bits are cleared.
- `exynos5250_pmu_init()` re-enables SYS watchdog reset requests by clearing disable/mask bits.
- `exynos5_powerdown_conf()` applies option-register tweaks before table writes.
- `exynos5250_pmu_data` exports the table and callbacks.

## Control Flow
The PMU core calls `exynos5250_pmu_init()` during PMU probe. Before entering a system powerdown mode, `exynos_sys_powerdown_conf()` calls `exynos5_powerdown_conf()`, then walks `exynos5250_pmu_config[]` to program mode-specific values.

## Dependencies
Depends on Exynos PMU register definitions, raw PMU read/write helpers, and PMU core callback/table handling.

## Integration Points
Used by the PMU core for compatible `samsung,exynos5250-pmu` when ARM PMU data is enabled. The watchdog reset changes integrate with system reset behavior.

## Risks
Watchdog reset masking and low-power option bits are sensitive; wrong values can prevent watchdog resets or break suspend/resume. Table coverage must match Exynos5250 register layout.

## Test/Build Signals
Build with `CONFIG_EXYNOS_PMU_ARM_DRIVERS`. Runtime validation includes functional watchdog reset behavior and reliable AFTR/LPA/SLEEP transitions on Exynos5250 hardware.
