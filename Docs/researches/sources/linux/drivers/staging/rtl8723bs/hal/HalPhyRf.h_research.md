# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalPhyRf.h

## Purpose
Defines the common RF power tracking interface shared by generic RF tracking code and RTL8723B-specific implementation.

## Important APIs and Data Structures
`enum pwrtrack_method` defines `BBSWING`, `TXAGC`, and `MIX_MODE`. Function pointer typedefs `FuncSetPwr`, `FuncLCK`, and `FuncSwing` describe chip hooks for power application, LC calibration, and delta swing table selection. `struct txpwrtrack_cfg` carries swing table sizes, thresholds, RF path count, thermal register address, and those hooks. Public functions are `ConfigureTxpowerTrack`, `ODM_ClearTxPowerTrackingState`, and `ODM_TXPowerTrackingCallback_ThermalMeter`.

## Control Flow
The header has no executable flow. It defines the configuration object that `HalPhyRf.c` fills and then consumes while performing thermal power tracking.

## Dependencies
It expects `struct dm_odm_t`, `struct adapter`, integer types, and related RF constants to be available from earlier includes. It is protected by `__HAL_PHY_RF_H__`.

## Integration Points
Included by RF calibration and ODM code. `HalPhyRf.c` implements the generic API, and `HalPhyRf_8723B.c` provides the chip-specific callbacks assigned into `txpwrtrack_cfg`.

## Risks
The callback interface is only type-safe at compile time; semantic expectations such as table sizes and RF path count must be consistent with the chip implementation. Include order matters because required struct declarations are not provided in this header.

## Test and Build Signals
Build signals are signature compatibility between `HalPhyRf.c` and `HalPhyRf_8723B.c`. Runtime signals are successful configuration of non-null callbacks before thermal tracking uses them.
