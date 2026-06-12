# Research: sources/linux/drivers/phy/samsung/phy-exynosautov920-ufs.c

## Purpose
This file provides ExynosAuto v920 UFS PHY calibration data and a custom CDR lock wait routine for the shared Samsung UFS PHY driver.

## Important APIs and Data Structures
It defines a `0x200` lane offset macro, large pre-init configuration table, pre/post HS power config arrays, and exported `exynosautov920_ufs_phy`. `exynosautov920_ufs_phy_wait_cdr_lock()` polls a dedicated CDR lock offset and toggles CDR-related lane registers when lock is not observed.

## Control Flow
The shared core applies pre-init and HS transition tables through `samsung_ufs_phy_config()`. After HS power mode changes, the drvdata wait hook loops up to `RETRY_CNT`, delays, reads the lane-specific CDR lock register, and either finalizes CDR programming or disables/enables CDR before retrying.

## Dependencies
This file depends on `phy-samsung-ufs.h`, delay helpers, MMIO reads through the shared UFS PHY state, and the shared PMU/clock/calibration framework.

## Integration Points
It is built into the aggregate Samsung UFS object and selected by `samsung,exynosautov920-ufs-phy`. The header also declares `exynosautov920_ufs_phy_wait_cdr_lock()` for shared visibility.

## Risks
The custom CDR loop is timing-sensitive and can return `-ETIMEDOUT` after repeated toggles. The file uses both a generic CDR status offset in drvdata and a dedicated custom lock offset, so future changes must not conflate them. The large pre-init table is vulnerable to ordering and lane-offset mistakes.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals include successful PMU isolation at `0x708`, no custom CDR timeout messages, and UFS link operation across HS mode changes.
