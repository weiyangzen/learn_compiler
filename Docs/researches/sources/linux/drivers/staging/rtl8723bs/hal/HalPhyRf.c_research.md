# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalPhyRf.c

## Purpose
Provides chip-dispatched RF power tracking support and common thermal-meter handling for RTL8723BS. It resets power tracking state, configures chip-specific tracking callbacks, reads thermal data, averages it, performs LCK when needed, computes swing deltas, and applies TX power compensation.

## Important APIs and Data Structures
`ConfigureTxpowerTrack` fills a `struct txpwrtrack_cfg` by delegating to `ConfigureTxpowerTrack_8723B`. `ODM_ClearTxPowerTrackingState` resets OFDM/CCK swing indices, delta offsets, remnant indices, modify flags, and thermal baselines in `struct dm_odm_t` and `RFCalibrateInfo`. `ODM_TXPowerTrackingCallback_ThermalMeter` is the central tracking callback using `txpwrtrack_cfg` function pointers and delta swing tables.

## Control Flow
The thermal callback builds the chip config, selects delta swing tables, increments tracking counters, reads RF thermal register 0x42 through the configured address, and exits if tracking is disabled or EEPROM thermal data is invalid. It updates a ring of thermal samples, averages valid samples, computes deltas from last tracking and last LCK thermal values, optionally invokes LCK, then computes per-path delta power indices using the up/down tables. It clamps OFDM/CCK indices, applies power changes through the configured `ODM_TxPwrTrackSetPwr` method when offsets changed, updates base swing indices and the stored thermal value, and resets `TXPowercount`.

## Dependencies
The file includes `odm_precomp.h` and depends on `GET_HAL_DATA`, `struct adapter`, `struct dm_odm_t`, `struct hal_com_data`, RF path constants, swing table sizes, `PHY_QueryRFReg`, and RTL8723B-specific functions declared in `HalPhyRf_8723B.h`.

## Integration Points
Called by ODM watchdog or thermal tracking work in the broader driver. It integrates with generated TX power tracking tables from `HalHWImg8723B_RF.c` through `RFCalibrateInfo` and with chip-specific application logic in `HalPhyRf_8723B.c`.

## Risks
Thermal and power-index fields include unsigned types while negative deltas are represented through arithmetic assignments, so bounds and sign behavior must match the original driver assumptions. The code references RF path B offsets even when the configured path count may be one, though application loops use `RfPathCount`. If EEPROM thermal meter is invalid, tracking silently stops. Misconfigured delta tables cause incorrect TX power compensation.

## Test and Build Signals
Build signals are resolved chip-specific power tracking symbols and RF helper APIs. Runtime signals include increasing `TXPowerTrackingCallbackCnt`, stable averaged thermal readings, LCK triggering when deltas exceed threshold, bounded swing indices, and observed calls to `PHY_SetTxPowerIndexByRateSection` or IQ matrix updates only when offsets change.
