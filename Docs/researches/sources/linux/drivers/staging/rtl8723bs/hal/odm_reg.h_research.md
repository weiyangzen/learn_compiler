# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_reg.h

## Purpose
`odm_reg.h` defines a general, non-suffixed ODM register map for MAC, BB, RF, antenna detection, PSD, and path-diversity registers.

## Important APIs/Data Structures
- MAC constants include `ODM_BB_RESET`, `ODM_DUMMY`, EDCA parameters, and `ODM_TXPAUSE`.
- BB constants include page 8/A/C/D/E addresses for AGC, CCK, OFDM false alarms, RX antenna, TXAGC, and training.
- RF constants include `RF_T_METER_OLD`, `RF_T_METER_NEW`, `ODM_GAIN_SETTING`, and `ODM_CHANNEL`.
- Misc constants include `ODM_DPDT`, `ODM_PSDREG`, path diversity registers, and `BIT_FA_RESET`.

## Control Flow
This is a constants-only header; runtime behavior comes from modules that pass these addresses into `rtw_read*`, `rtw_write*`, `PHY_Query*`, and `PHY_Set*`.

## Dependencies
It depends on bit macros such as `BIT0` from driver/kernel headers.

## Integration Points
Included by `odm_precomp.h`. Some modules use these general constants directly, such as `RF_T_METER_NEW` in TX power tracking and older ODM routines that predate the 11n suffix abstraction.

## Risks
The file overlaps conceptually with `odm_RegDefine11N.h`; choosing the wrong constant namespace can cause confusion. It also contains registers for features not active in this subset, so presence is not evidence of use.

## Test/Build Signals
Build validates constant availability. Runtime tests are indirect: thermal meter triggering, EDCA writes, false-alarm reads, and BB power-save register writes should touch expected addresses.
