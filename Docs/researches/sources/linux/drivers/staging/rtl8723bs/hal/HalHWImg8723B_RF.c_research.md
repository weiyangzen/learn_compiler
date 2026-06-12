# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalHWImg8723B_RF.c

## Purpose
Contains generated RTL8723B RF hardware image data and loaders for RadioA register initialization, SDIO TX power tracking delta swing tables, and regulatory/channel TX power limit data.

## Important APIs and Data Structures
`ODM_ReadAndConfig_MP_8723B_RadioA` loads the RF RadioA register/value table. `ODM_ReadAndConfig_MP_8723B_TxPowerTrack_SDIO` copies generated delta swing arrays into `pDM_Odm->RFCalibrateInfo`. `ODM_ReadAndConfig_MP_8723B_TXPWR_LMT` emits six-string records from `Array_MP_8723B_TXPWR_LMT` to `odm_ConfigBB_TXPWR_LMT_8723B`. Static delta swing arrays cover 2.4 GHz path A/B, positive/negative temperature deltas, and CCK-specific variants.

## Control Flow
The RadioA loader iterates through offset/value pairs and uses the same generated conditional parser as the BB/MAC files; plain entries call `odm_ConfigRF_RadioA_8723B`. The TX power tracking loader performs fixed-size `memcpy` operations into calibration state. The TX power limit loader iterates six strings at a time: regulation, bandwidth, rate, RF path, channel, and value.

## Dependencies
The file includes `linux/kernel.h` and `odm_precomp.h`. It depends on RF/ODM config helpers, `struct dm_odm_t`, `struct odm_rf_cal_t`, `DELTA_SWINGIDX_SIZE`, condition macros, and the calibration arrays inside `RFCalibrateInfo`.

## Integration Points
RF initialization calls `ODM_ReadAndConfig_MP_8723B_RadioA` before calibration. Power tracking setup depends on `ODM_ReadAndConfig_MP_8723B_TxPowerTrack_SDIO` to populate the delta tables later selected by `GetDeltaSwingTable_8723B` in `HalPhyRf_8723B.c`. TX power limit data integrates with regulatory/channel transmit-power calculation.

## Risks
Generated RF values are sensitive to chip cut, board type, package, and interface. The string table is positional; missing or extra strings corrupt all subsequent TX power limit records. The version functions declared in the header are not visibly defined here, which can create unresolved symbols if used. `memcpy` assumes destination arrays are at least `DELTA_SWINGIDX_SIZE` bytes.

## Test and Build Signals
Build signals include resolved ODM config helpers and matching calibration struct fields. Runtime signals include successful RF bring-up, valid temperature power tracking response, regulatory power limits loaded for channels 1-14 and 20/40 MHz modes, and stable RF calibration after RadioA programming.
