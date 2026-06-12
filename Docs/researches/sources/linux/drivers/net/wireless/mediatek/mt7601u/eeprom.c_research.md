# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/eeprom.c

## Purpose
This file reads MT7601U EFUSE/EEPROM data and converts it into driver calibration, regulatory, MAC address, power, RSSI, and TSSI parameters.

## Important APIs/Data Structures
The exported entry is `mt7601u_eeprom_init`. Internal helpers read EFUSE blocks, validate physical usage map, detect TSSI, set chip capabilities, channel power, country region, RF frequency offset, RSSI offsets, per-rate power tables, and TSSI parameters. It fills `struct mt7601u_eeprom_params`.

## Control Flow
Initialization first checks the EFUSE usage map, allocates `dev->ee`, reads the 256-byte logical EEPROM in 16-byte chunks, logs version data, applies MAC address, parses capabilities and power/regulatory fields, writes per-rate power registers, and stores TSSI calibration fields.

## Dependencies
Dependencies include MT7601U register access/polling, `eeprom.h`, `mac.h`, unaligned access helpers, ether address validation, and TX power register definitions.

## Integration Points
`init.c` calls this before PHY initialization and before registering supported channels. `debugfs.c`, PHY calibration, MAC address setup, and channel/power logic consume the parsed EEPROM data.

## Risks
Invalid EFUSE content is common, so field validation and defaults are critical. Unsupported default EEPROM files are explicitly rejected. Regulatory bounds and power parsing affect legal channel exposure and transmit power.

## Test/Build Signals
Runtime signals include EEPROM version logs, valid MAC address programming, channel range selection, no EFUSE timeout, and debugfs `eeprom_param` showing parsed values.
