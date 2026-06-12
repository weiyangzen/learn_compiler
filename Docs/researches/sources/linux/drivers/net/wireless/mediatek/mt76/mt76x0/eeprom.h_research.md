# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x0/eeprom.h

## Purpose
This header declares the MT76x0 EEPROM helper interface and small inline utilities used by common initialization and PHY code.

## Important APIs/data structures
The header exports `MT76X0U_EE_MAX_VER` and `MT76X0_EEPROM_SIZE`, declares `mt76x0_eeprom_init()`, `mt76x0_read_rx_gain()`, `mt76x0_get_tx_power_per_rate()`, and `mt76x0_get_power_info()`, and includes the shared `mt76x02_eeprom.h` map. `s6_to_s8()` converts signed 6-bit EEPROM power fields into signed 8-bit values. `mt76x0_tssi_enabled()` checks `MT_EE_NIC_CONF_1_TX_ALC_EN` to determine whether TSSI/ALC power compensation is enabled.

## Control flow
The header only contains inline logic. `s6_to_s8()` masks to six bits and subtracts 64 when the sign bit is present. `mt76x0_tssi_enabled()` reads EEPROM configuration through `mt76x02_eeprom_get()` and returns a boolean based on the TX ALC enable bit.

## Dependencies
It depends on `../mt76x02_eeprom.h` for EEPROM offsets and bit definitions, and on Linux bit macros such as `GENMASK` and `BIT` through included headers. It forward-declares `struct mt76x02_dev`.

## Integration points
`eeprom.c` implements the declared functions. `phy.c` uses `mt76x0_tssi_enabled()` to select TSSI calibration or temperature-based compensation and uses the EEPROM helper declarations for power and RX gain setup. `init.c` relies on the init and channel-power helpers during hardware registration.

## Risks
The signed conversion must match EEPROM field encoding; changing it affects all per-rate power limits. The TSSI helper directly reads EEPROM state and assumes the EEPROM image is already loaded. Calling it before `mt76x0_eeprom_init()` would use invalid calibration data.

## Test/build signals
Build signals are straightforward: missing declarations or include regressions will surface in `eeprom.c`, `init.c`, and `phy.c`. Runtime validation should compare decoded power values and TSSI enablement against known EEPROM images.
