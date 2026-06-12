# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalHWImg8723B_BB.h

## Purpose
Declares the RTL8723B baseband hardware image loader APIs for AGC table, PHY register table, and PHY register power-gain table.

## Important APIs and Data Structures
The header exposes `ODM_ReadAndConfig_MP_8723B_AGC_TAB`, `ODM_ReadAndConfig_MP_8723B_PHY_REG`, `ODM_ReadAndConfig_MP_8723B_PHY_REG_PG`, and `ODM_GetVersion_MP_8723B_PHY_REG_PG`. All functions take or imply `struct dm_odm_t`, which carries the adapter's ODM hardware identity and calibration state.

## Control Flow
There is no executable flow in the header. The declarations support the initialization sequence that loads AGC, PHY, and PHY power-gain data from `HalHWImg8723B_BB.c`.

## Dependencies
The header expects `struct dm_odm_t` and `u32` to be defined by prior includes, usually through `odm_precomp.h` or the HAL include chain. It uses an include guard `__INC_MP_BB_HW_IMG_8723B_H`.

## Integration Points
Included by ODM/HAL initialization code that invokes generated register loaders. It pairs directly with `HalHWImg8723B_BB.c`.

## Risks
The version function is declared here but not visibly defined in the paired source file. If any caller references it without an implementation elsewhere, linking fails. The header does not include the type definitions it uses, so include order matters.

## Test and Build Signals
Build signals are successful compilation of callers with the right prior type includes and no unresolved `ODM_GetVersion_MP_8723B_PHY_REG_PG` references. Runtime signals are successful execution of the three loader functions during RTL8723B PHY initialization.
