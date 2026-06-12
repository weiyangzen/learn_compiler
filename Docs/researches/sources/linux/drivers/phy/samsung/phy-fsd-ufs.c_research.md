# Research: sources/linux/drivers/phy/samsung/phy-fsd-ufs.c

## Purpose
This file provides FSD SoC UFS PHY drvdata and minimal calibration tables for the shared Samsung UFS PHY driver.

## Important APIs and Data Structures
It defines `fsd_pre_init_cfg`, empty pre/post HS tables, `fsd_ufs_phy_cfgs`, one-clock `fsd_ufs_phy_clks`, and exported `fsd_ufs_phy`. The drvdata supplies PMU isolation fields, CDR lock status offset `0x6e`, and the shared lock wait helper.

## Control Flow
The shared Samsung UFS core applies the pre-init config at the initial calibration state. Later HS calibration states walk empty sentinel-only tables, then the shared core can still perform CDR lock polling through the configured wait hook.

## Dependencies
The file depends on `phy-samsung-ufs.h` for config macros, power-mode descriptors, drvdata layout, and `samsung_ufs_phy_wait_for_lock_acq()`.

## Integration Points
It is linked into the aggregate UFS object and selected by the shared match table for `tesla,fsd-ufs-phy`.

## Risks
The sparse HS tables mean the SoC relies mostly on pre-init defaults and common lock polling. Clock naming is limited to `ref_clk`; device tree must match. PMU isolation at offset `0x724` must be correct for FSD.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals are successful `ref_clk` enablement, PMU isolation toggling, no CDR timeout at offset `0x6e`, and successful UFS link startup.
