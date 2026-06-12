# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_DynamicTxPower.c

## Purpose
Initializes dynamic transmit power bookkeeping for RTL8723BS ODM, but does not implement an active adjustment loop in this file.

## Important APIs/Data Structures
Exports `odm_DynamicTxPowerInit`. It reads `struct dm_odm_t`, resolves `struct adapter`, `struct hal_com_data`, and `struct dm_priv`, then initializes `bDynamicTxPowerEnable`, `LastDTPLvl`, and `DynamicTxHighPowerLvl`.

## Control Flow
The function is a straight-line initializer. It disables dynamic TX power and sets both previous and current high-power levels to normal.

## Dependencies
Includes `odm_precomp.h`; depends on `GET_HAL_DATA`, `struct dm_priv`, and high-power level constants from `odm_DynamicTxPower.h`.

## Integration Points
Called by `ODM_DMInit` as part of dynamic mechanism initialization. `rtl8723b_dm.c` includes `ODM_BB_DYNAMIC_TXPWR` in the support ability mask, but this file only initializes state.

## Risks
The support ability can advertise dynamic TX power even though no periodic adjustment appears in this file. Consumers must not assume this initializer enables active power reduction.

## Test/Build Signals
Build validates `dm_priv` fields and constants. Runtime checks should confirm init leaves dynamic TX power disabled unless another module explicitly enables and handles it.
