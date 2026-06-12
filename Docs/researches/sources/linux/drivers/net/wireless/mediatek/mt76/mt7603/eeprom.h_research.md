# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/eeprom.h

## Purpose
This header defines MT7603 EEPROM byte offsets, EEPROM source identifiers, and NIC configuration bit masks used by EEPROM, MCU, initialization, and channel setup code.

## Important APIs/Data Structures
- `enum mt7603_eeprom_field` assigns offsets for chip ID, version, MAC address, NIC config, RSSI offsets, TX power tables, temperature/XTAL calibration, ELAN values, and TSSI fields.
- `enum mt7603_eeprom_source` names PROM, efuse, and flash sources.
- `MT_EE_NIC_CONF_0_RX_PATH` and `MT_EE_NIC_CONF_0_TX_PATH` decode antenna path counts.
- `MT_TX_POWER_GROUP_SIZE_5G` and `MT_TX_POWER_GROUPS_5G` document 5 GHz power table layout.

## Control Flow
There is no executable control flow in this header. Runtime code indexes into `dev->mt76.eeprom.data` using these constants to validate EEPROM, copy MAC address, derive antenna masks, upload calibration bytes to firmware, and build TX power requests.

## Dependencies
The header includes `mt7603.h` for kernel bit macros and shared device context. It is consumed by `eeprom.c`, `init.c`, `main.c`, and `mcu.c`.

## Integration Points
The constants are the contract between raw EEPROM/efuse layout and driver logic. Firmware command builders in `mcu.c` use the same offsets as local power and calibration logic, keeping host and firmware views aligned.

## Risks
Offset mistakes directly corrupt calibration, power, or MAC address interpretation. Some fields are byte-level while others are read as words, so callers must preserve endian and width expectations.

## Test/Build Signals
Build signals are consumers compiling after enum changes. Runtime signals include correct EEPROM validation, expected TX power programming, proper RSSI offsets, and no firmware calibration errors after `mt7603_mcu_set_eeprom()`.
