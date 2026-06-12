# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.h

## Purpose
Declares RTL8723B-specific RF power tracking, IQ calibration, LC calibration, and selected calibration helper APIs.

## Important APIs and Data Structures
Constants include `IQK_DELAY_TIME_8723B`, `IQK_DEFERRED_TIME_8723B`, `index_mapping_NUM_8723B`, `AVG_THERMAL_NUM_8723B`, and `RF_T_METER_8723B`. Public declarations include `ConfigureTxpowerTrack_8723B`, `ODM_TxPwrTrackSetPwr_8723B`, `PHY_IQCalibrate_8723B`, `ODM_SetIQCbyRFpath`, `PHY_LCCalibrate_8723B`, `PHY_DigitalPredistortion_8723B`, and ADDA/MAC helper prototypes.

## Control Flow
The header has no executable control flow. It defines the chip-specific hooks consumed by `HalPhyRf.c` and other RF initialization/calibration paths.

## Dependencies
It expects `struct txpwrtrack_cfg`, `struct dm_odm_t`, `struct adapter`, `enum pwrtrack_method`, and integer types to be visible from prior includes. It uses include guard `__HAL_PHY_RF_8723B_H__`.

## Integration Points
Paired with `HalPhyRf_8723B.c`. `ConfigureTxpowerTrack` in `HalPhyRf.c` calls `ConfigureTxpowerTrack_8723B`, and thermal tracking later calls the configured callbacks declared here.

## Risks
Several declared helper APIs, including `PHY_DigitalPredistortion_8723B` and underscore-prefixed save/path/MAC helpers, are not visibly implemented as non-static matching symbols in the paired source file. If referenced externally, they may cause link failures. Include order matters for type declarations.

## Test and Build Signals
Build signals are no unresolved references for declarations actually used by other compilation units. Runtime signals are successful thermal tracking callback configuration and successful IQK/LCK calls through these APIs.
