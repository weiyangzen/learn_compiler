# Research: sources/linux/drivers/phy/samsung/phy-samsung-ufs.h

## Purpose
This header defines the shared contract between the Samsung UFS PHY core and SoC-specific UFS PHY data files. It standardizes register config entries, power-mode descriptors, PMU isolation metadata, drvdata, and helper prototypes.

## Important APIs and Data Structures
Important macros include `PHY_COMN_REG_CFG`, `PHY_TRSV_REG_CFG_OFFSET`, `PHY_TRSV_REG_CFG`, `END_UFS_PHY_CFG`, `PHY_APB_ADDR`, and power-mode helpers such as `PWR_MODE_HS_G3_SER_B`. Key structures are `samsung_ufs_phy_cfg`, `samsung_ufs_phy_pmu_isol`, `samsung_ufs_phy_drvdata`, and `samsung_ufs_phy`. Inline helpers are `get_samsung_ufs_phy()` and `samsung_ufs_phy_ctrl_isol()`.

## Control Flow
The header itself has no runtime flow, but its fields drive the shared core. SoC files provide arrays of `samsung_ufs_phy_cfg` ending in `END_UFS_PHY_CFG`; the core walks those arrays, chooses lane offsets from `off_0`/`off_1`, and calls optional wait hooks from `samsung_ufs_phy_drvdata`. Isolation control writes PMU bits through `regmap_update_bits()`.

## Dependencies
The header depends on generic PHY definitions and regmap. It declares shared helpers implemented by the Samsung UFS core and by ExynosAuto v920-specific code, plus extern drvdata symbols from all listed UFS SoC data files.

## Integration Points
Every listed Samsung UFS source includes this header. The Makefile aggregate links the core and SoC data files so the extern drvdata declarations resolve for the OF match table.

## Risks
Power-mode descriptors are compact bit fields; incorrect masks or descriptor combinations can cause calibration entries to apply in the wrong mode. `END_UFS_PHY_CFG` relies on `id == 0` termination. `samsung_ufs_phy_ctrl_isol()` uses inverted-looking isolation semantics, writing zero when isolation is requested and `en` when isolation is disabled.

## Test and Build Signals
Build signals are successful compilation of the aggregate UFS object and resolution of all extern drvdata symbols. Runtime signals are correct interpretation of sentinel-terminated tables, PMU isolation updates, and lane-specific writes for one- and two-lane PHYs.
