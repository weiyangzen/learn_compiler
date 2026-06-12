# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.c

## Purpose
Implements BB/RF power-saving state transitions based on RSSI, with register save/restore for normal and RF-save modes.

## Important APIs/Data Structures
Exports `odm_DynamicBBPowerSavingInit` and `ODM_RF_Saving`. Uses `struct ps_t` inside `struct dm_odm_t` to store previous/current CCA and RF states, initialization flag, minimum RSSI, and saved register fields.

## Control Flow
Initialization sets CCA/RF states to max/unknown. On first `ODM_RF_Saving`, the file snapshots selected BB register fields. It then chooses `RF_Save`, `RF_Normal`, or `RF_MAX` using RSSI hysteresis, with special higher thresholds for patch ID 40. If the state changes, it writes a group of BB registers for RF-save mode or restores saved values for normal mode.

## Dependencies
Includes `odm_precomp.h`; depends on `PHY_QueryBBReg`, `PHY_SetBBReg`, register addresses `0x874`, `0xc70`, `0x85c`, `0xa74`, and `0x818`, plus RF state constants from `odm.h`.

## Integration Points
Initialized by `ODM_DMInit`. The header aliases `dm_RF_Saving` to `ODM_RF_Saving`, allowing other ODM code to invoke it.

## Risks
The function assumes saved register snapshots are valid after first initialization. RSSI `0xFF` forces unknown state. Direct magic register writes make hardware-revision sensitivity high.

## Test/Build Signals
Build validates state constants and register helpers. Runtime validation should check state transitions at RSSI thresholds and verify registers restore after forced normal mode.
