# Research: sources/linux/drivers/phy/samsung/phy-samsung-ufs.c

## Purpose
This file implements the shared Samsung UFS PHY core. It creates the generic PHY provider, applies SoC calibration tables, controls PMU isolation and clocks, handles Hibern8 notifications, and dispatches SoC-specific lock wait callbacks.

## Important APIs and Data Structures
Core state is `struct samsung_ufs_phy` from the companion header. The main exported helper is `samsung_ufs_phy_config()`, which writes common or lane-specific PMA registers. `samsung_ufs_phy_wait_for_lock_acq()` polls PLL and CDR lock bits. Generic PHY operations are init, exit, power_on, power_off, calibrate, set_mode, and notify_phystate.

## Control Flow
Probe matches OF compatible data to a `samsung_ufs_phy_drvdata`, maps `phy-pma`, resolves `samsung,pmu-syscon`, creates a generic PHY, copies drvdata pointers, optionally overrides isolation offset from the phandle argument, initializes clocks, and registers `of_phy_simple_xlate`. Runtime init sets lane count and starts at `CFG_PRE_INIT`. Power-on disables isolation, enables clocks, and applies pre-init calibration. Explicit calibrate calls advance through pre-init, post-init, pre-HS-power, and post-HS-power states, applying config arrays and optional wait hooks. Power-off disables clocks and re-enables isolation.

## Dependencies
The core depends on generic PHY, OF matching, platform MMIO, regmap/syscon, bulk clocks, readl polling, and SoC drvdata defined in the listed UFS data files.

## Integration Points
The match table maps GS101, Exynos7, ExynosAuto v9/v920, and FSD compatibles to their drvdata. UFS host drivers interact through generic PHY power/calibrate/mode/notify APIs. Hibern8 notifications use `PHY_UFS_HIBERN8_ENTER` and `PHY_UFS_HIBERN8_EXIT`.

## Risks
The calibration state machine advances even on some error paths after `out`, so callers must handle returned errors and state consistency carefully. Config arrays require sentinel termination. Lane count comes from `phy->attrs.bus_width`, with a default of one lane before init. PMU isolation polarity is encoded in `samsung_ufs_phy_ctrl_isol()` and is easy to misread.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals include successful `phy-pma` mapping, clock acquisition, PMU isolation toggling, calibration state progression, PLL/CDR polling success, and UFS link startup plus Hibern8 enter/exit stability.
