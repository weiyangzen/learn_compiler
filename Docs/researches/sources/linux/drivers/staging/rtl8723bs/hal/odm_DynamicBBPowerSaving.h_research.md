# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_DynamicBBPowerSaving.h

## Purpose
Declares BB dynamic power-saving state and public APIs.

## Important APIs/Data Structures
Defines `struct ps_t` with CCA/RF state tracking, RSSI minimum, initialization flag, and saved BB register values. Declares `ODM_RF_Saving` and `odm_DynamicBBPowerSavingInit`, and defines `dm_RF_Saving` as an alias.

## Control Flow
No executable flow exists here. The state fields support init, first-use register snapshot, RSSI-driven RF save/normal selection, and restore.

## Dependencies
Relies on ODM include context for integer and bool types and state constants defined in `odm.h`.

## Integration Points
Included by `odm.h`; `struct ps_t` is embedded in `struct dm_odm_t`.

## Risks
State is compact but hardware-specific; saved register fields must match the implementation's bit extraction and restore masks.

## Test/Build Signals
Compile success validates declarations. Runtime signals are covered through `odm_DynamicBBPowerSaving.c`.
