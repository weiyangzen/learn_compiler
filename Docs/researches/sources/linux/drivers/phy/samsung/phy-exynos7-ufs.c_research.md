# Research: sources/linux/drivers/phy/samsung/phy-exynos7-ufs.c

## Purpose
This file provides Exynos7-specific UFS PHY calibration data and drvdata for the shared Samsung UFS PHY driver.

## Important APIs and Data Structures
The file defines `samsung_ufs_phy_cfg` arrays for pre-init, pre-HS-power, and post-HS-power states. `exynos7_ufs_phy_cfgs` indexes those arrays by `CFG_*` tags. Exported `exynos7_ufs_phy` supplies PMU isolation fields, clock names, CDR lock offset, and `samsung_ufs_phy_wait_for_lock_acq` as the CDR wait hook.

## Control Flow
The shared UFS PHY core selects this drvdata for the Exynos7 compatible. During each calibration phase, the core walks the selected config array and writes common or transmit/receive lane registers. After HS power configuration, the shared wait hook polls PLL/CDR lock.

## Dependencies
This file depends on definitions from `phy-samsung-ufs.h`, including config macros, power-mode descriptors, and the shared lock wait helper.

## Integration Points
It is linked into `phy-exynos-ufs.o` by the Samsung Makefile and referenced by the Samsung UFS core match table for `samsung,exynos7-ufs-phy`.

## Risks
Calibration values are opaque hardware constants and ordered writes matter. Clock list names must match device tree. The CDR status offset must match Exynos7 PMA layout or lock polling will fail.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals include successful clock acquisition, PMU isolation toggling at offset `0x720`, and UFS link startup through the shared calibration state machine.
