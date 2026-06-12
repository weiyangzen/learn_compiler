# Research: sources/linux/drivers/phy/samsung/phy-exynosautov9-ufs.c

## Purpose
This file provides ExynosAuto v9 UFS PHY calibration data and drvdata for the shared Samsung UFS PHY driver.

## Important APIs and Data Structures
It defines `PHY_TRSV_REG_CFG_AUTOV9()` with a `0x50` transmit/receive channel offset, pre-init and pre-HS-power config arrays, `exynosautov9_ufs_phy_cfgs`, and exported `exynosautov9_ufs_phy`. The drvdata supplies PMU isolation offset `0x728`, one `ref_clk`, CDR status offset `0x5e`, and the shared lock wait function.

## Control Flow
The shared UFS core applies the pre-init table before link startup and the pre-HS-power table before HS power mode changes. The common calibration state machine advances through empty or present config slots and invokes the shared CDR wait hook after HS power where applicable.

## Dependencies
This file depends on `phy-samsung-ufs.h` macros and shared Samsung UFS PHY operations. It assumes the common core handles PMU isolation, clocks, lane iteration, and generic PHY callbacks.

## Integration Points
It is part of the `phy-exynos-ufs.o` aggregate and is selected for `samsung,exynosautov9-ufs-phy` by the shared match table.

## Risks
The Auto v9 lane offset differs from the default Samsung UFS helper, so using the wrong macro would write the wrong lane registers. Empty config phases must remain acceptable to the shared state machine. Incorrect PMU isolation values can keep the embedded combo PHY isolated.

## Test and Build Signals
Build signal is `CONFIG_PHY_SAMSUNG_UFS`. Runtime signals are successful `ref_clk` acquisition, PMU isolation control at `0x728`, and UFS HS mode entry without CDR lock timeout.
