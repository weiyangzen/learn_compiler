# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/eeprom.h

## Purpose
This header defines the MT7601U EEPROM/EFUSE layout, calibration data structures, and signed-6-bit power conversion helpers.

## Important APIs/Data Structures
Key definitions include `MT7601U_EEPROM_SIZE`, `enum mt76_eeprom_field`, NIC config masks, TX power offsets, EFUSE usage map bounds, `enum mt7601u_eeprom_access_modes`, `struct power_per_rate`, `struct mt7601u_rate_power`, `struct reg_channel_bounds`, and `struct mt7601u_eeprom_params`. Helpers `s6_validate`, `s6_to_int`, and `int_to_s6` convert hardware signed power fields.

## Control Flow
Only inline conversion helpers have executable behavior. They clamp or sign-extend six-bit power values for use by EEPROM parsing and PHY power programming.

## Dependencies
The header relies on Linux bit macros and the forward-declared `struct mt7601u_dev`.

## Integration Points
`eeprom.c`, `debugfs.c`, and PHY/TX power code use these offsets and parsed structures to configure MAC/PHY behavior.

## Risks
Offsets are hardware ABI. Mistakes can parse the wrong EEPROM bytes, causing invalid MAC addresses, channels, RSSI correction, or power limits. Signed conversion helpers must preserve the hardware six-bit representation.

## Test/Build Signals
Build validates consumers. Runtime signals are sane EEPROM debugfs output and correct power/channel behavior across channels.
