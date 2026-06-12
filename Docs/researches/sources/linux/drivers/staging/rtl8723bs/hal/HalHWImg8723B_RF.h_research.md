# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.h

## Purpose
Declares the RTL8723B generated RF hardware image loaders for RadioA, SDIO TX power tracking, and TX power limit data.

## Important APIs and Data Structures
The public APIs are `ODM_ReadAndConfig_MP_8723B_RadioA`, `ODM_ReadAndConfig_MP_8723B_TxPowerTrack_SDIO`, and `ODM_ReadAndConfig_MP_8723B_TXPWR_LMT`. It also declares `ODM_GetVersion_MP_8723B_TxPowerTrack_SDIO` and `ODM_GetVersion_MP_8723B_TXPWR_LMT`.

## Control Flow
No executable control flow exists in the header. It declares the functions that HAL/ODM initialization uses to load RF tables and power metadata.

## Dependencies
The header expects prior definitions of `struct dm_odm_t` and `u32`. It uses include guard `__INC_MP_RF_HW_IMG_8723B_H`.

## Integration Points
Paired with `HalHWImg8723B_RF.c` and included by ODM/HAL initialization code and RF calibration setup paths.

## Risks
The declared version functions are not visibly implemented in the paired source file. Include order matters for type visibility. Any caller assuming version functions exist may introduce link failures.

## Test and Build Signals
Build signals are clean compilation of RF initialization code and no unresolved version-symbol references. Runtime signals are successful calls to the three loader APIs before RF calibration and TX power tracking.
