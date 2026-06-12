# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalPhyRf_8723B.c

## Purpose
Implements RTL8723B-specific RF calibration and transmit power tracking behavior. It applies OFDM/CCK swing changes, chooses delta swing tables, performs IQ calibration for S0/S1 antenna paths, saves/restores calibration registers, and performs LC calibration.

## Important APIs and Data Structures
Public APIs include `ConfigureTxpowerTrack_8723B`, `ODM_TxPwrTrackSetPwr_8723B`, `ODM_SetIQCbyRFpath`, `PHY_IQCalibrate_8723B`, and `PHY_LCCalibrate_8723B`. Important internal helpers include `setIqkMatrix_8723B`, `setCCKFilterCoefficient`, `GetDeltaSwingTable_8723B`, path A/B TX/RX IQK routines, IQK matrix fill routines, ADDA/MAC save/reload helpers, similarity comparison, and `phy_LCCalibrate_8723B`. Calibration data are stored in `pDM_Odm->RFCalibrateInfo`, including IQC matrices, LOK values, backups, thermal tables, and in-progress flags.

## Control Flow
Power tracking setup fills a `txpwrtrack_cfg` with RTL8723B table sizes, threshold, RF path count, thermal register, and callbacks. `ODM_TxPwrTrackSetPwr_8723B` determines current rate, chooses OFDM/CCK tracking limits, then applies TXAGC, BBSWING, or MIX_MODE compensation by programming IQ matrices, CCK filter coefficients, and TX power index sections. `PHY_IQCalibrate_8723B` guards power/calibration ability, handles restore and recovery paths, runs up to three IQK attempts, compares result similarity, fills final IQK matrices, saves recovery backups, restores BT grant state, and reapplies IQC by RF path for two-antenna mode. `PHY_LCCalibrate_8723B` waits for scanning to finish, marks LCK in progress, pauses TX or continuous TX, triggers RF LC calibration, applies an SDIO/package workaround, and restores TX/RF state.

## Dependencies
The file includes `drv_types.h` and `odm_precomp.h`. It depends on BB/RF register constants, `PHY_SetBBReg`, `PHY_QueryBBReg`, `PHY_SetRFReg`, `PHY_QueryRFReg`, `rtw_read8`, `rtw_write8`, `rtw_write32`, delay helpers, rate constants and conversion helpers, swing tables, `GET_HAL_DATA`, and RF calibration fields in ODM structures.

## Integration Points
`HalPhyRf.c` delegates configuration and thermal power adjustments to this file. Generated delta swing data loaded by `HalHWImg8723B_RF.c` are selected here. BT coexistence also manipulates antenna path and BT grant registers that this calibration code saves, changes, and restores around IQK/LCK.

## Risks
The code is highly register-order-sensitive and uses blocking delays during calibration. IQK changes antenna path and BT grant registers; failed restoration can disrupt coexistence. Several helper names exported in the header have leading-underscore prototypes, while the source mainly defines static similarly named versions without the underscore suffix exposed by the header, creating possible unresolved-symbol risk if external callers use those helper prototypes. `ODM_CheckPowerStatus` always returns true, so calibration may run even if the surrounding power state is not truly safe. Two-antenna and S0/S1 path mapping is easy to invert.

## Test and Build Signals
Build signals include resolved BB/RF register definitions, rate constants, swing tables, and exported symbols used by other RF code. Runtime signals include successful IQK final candidate selection, nonzero saved TxIQC/RxIQC and TxLOK data, `bIQKInProgress`/`bLCKInProgress` cleared after calibration, stable TX EVM/power after thermal changes, and preserved BT/Wi-Fi coexistence behavior after IQK and LCK.
