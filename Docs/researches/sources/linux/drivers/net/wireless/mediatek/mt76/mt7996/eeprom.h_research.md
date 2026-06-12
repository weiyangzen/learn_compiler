# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.h

## Purpose
This header defines MT7996-family EEPROM offsets, bitfields, band-selection values, and channel-group helper functions used by EEPROM parsing and power lookup.

## Important APIs/Data Structures
Important definitions include `enum mt7996_eeprom_field`, Wi-Fi configuration bitfields for band selection, TX/RX path, stream count, PA/LNA FEM configuration, rate-delta fields, `enum mt7996_eeprom_band`, `mt7996_get_channel_group_5g()`, and `mt7996_get_channel_group_6g()`.

## Control Flow
The only executable logic is inline channel grouping. 5 GHz channels map into five groups by threshold, while 6 GHz channels map channel values above 29 into 32-channel groups using `DIV_ROUND_UP()`.

## Dependencies
It includes `mt7996.h` and uses kernel bitfield macros. The definitions are consumed by `eeprom.c` and related MT7996 power/capability code.

## Integration Points
EEPROM parsing uses the offsets/bitfields to derive stream/path/band/FEM configuration. Target power lookup indexes the 5 GHz and 6 GHz power tables using the inline group helpers.

## Risks
Offsets and masks must match the EEPROM binary layout. Channel grouping errors directly affect transmit power selection. Adding new chip variants may require extending offsets or grouping assumptions.

## Test/Build Signals
Build validates enum/macro use in `eeprom.c`. Runtime signals include correct path/NSS extraction, band capability assignment, FEM validation, and target power values matching expected channel groups.
