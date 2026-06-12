# Research: sources/linux/drivers/phy/samsung/phy-gs101-ufs.c

## Purpose
This file provides Google Tensor GS101 UFS PHY calibration data, Hibern8 transition tables, and custom calibration/CDR wait hooks for the shared Samsung UFS PHY driver.

## Important APIs and Data Structures
It defines GS101-specific lane addressing with `PHY_GS101_LANE_OFFSET`, large pre-init tables, pre/post HS power tables, Hibern8 enter/exit tables, and exported `tensor_gs101_ufs_phy`. Custom hooks are `gs101_phy_wait_for_calibration()` and `gs101_phy_wait_for_cdr_lock()`.

## Control Flow
The shared core applies pre-init configs and then calls the GS101 calibration wait hook, which polls lane calibration completion. During HS power transitions, it applies HS tables and uses the GS101 CDR wait hook, which polls lock and toggles CDR override/enable bits on retry. Hibern8 notifications select post-enter or pre-exit config tables; exit also waits for CDR lock through the shared notification path.

## Dependencies
The file depends on `phy-samsung-ufs.h`, polling/delay helpers, and the shared Samsung UFS PHY core for lane iteration, PMU isolation, clocks, and notification dispatch.

## Integration Points
It is part of `phy-exynos-ufs.o` and selected by the shared match table for `google,gs101-ufs-phy`. Hibern8 integration connects to UFS PHY notify states in the common core.

## Risks
The pre-HS table lacks an explicit `END_UFS_PHY_CFG` sentinel even though the shared iterator expects sentinel-terminated arrays, so this source deserves focused review. The custom CDR retry loop directly writes registers and may timeout if lane status bits change. Hibern8 tables are mode-sensitive and can regress low-power transitions.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals include calibration done polling, CDR lock after HS power and Hibern8 exit, correct PMU isolation at `0x3ec8`, and successful GS101 UFS suspend/resume cycles.
