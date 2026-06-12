# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/eeprom.c

## Purpose
This file loads, validates, selects defaults for, and parses MT7996-family EEPROM data. It derives hardware capabilities, MAC address, band support, antenna/chain masks, target power, power deltas, and background radar capability.

## Important APIs/Data Structures
Important APIs are `mt7996_eeprom_parse_hw_cap()`, `mt7996_eeprom_init()`, `mt7996_eeprom_get_target_power()`, `mt7996_eeprom_get_power_delta()`, and `mt7996_eeprom_has_background_radar()`. Internal helpers validate chip ID, choose default EEPROM firmware name by chip/variant/FEM, parse stream/path/NSS fields, validate default-vs-device variant compatibility, load EEPROM/efuse/ext EEPROM blocks, and parse efuse chip capabilities.

## Control Flow
EEPROM load initializes mt76 EEPROM storage, accepts valid flash EEPROM when present, otherwise reads external EEPROM or efuse blocks through MCU. If efuse has too many free blocks or validation fails, it falls back to the selected default binary. Variant validation checks FEM encoding and ensures requested TX/RX path/NSS do not exceed the default image. Hardware capability parsing combines EEPROM stream data with MCU chip config limits, sets EHT/WTBL size group, clamps path/NSS, marks auxiliary RX, computes antenna and chain masks with per-band chain shifts, and sets band capabilities. Init then copies the MAC address and applies mt76 EEPROM overrides.

## Dependencies
It depends on Linux firmware loading, mt76 EEPROM helpers, MT7996 MCU efuse/chip-config commands, variant constants from `mt7996.h`, and field definitions from `eeprom.h`.

## Integration Points
Device initialization calls `mt7996_eeprom_init()` before PHY capability setup. Regulatory/TX power code uses target power and power delta helpers. Radar/DFS feature setup can use background radar capability results.

## Risks
Wrong default binary selection can misrepresent FEM or stream paths. EEPROM fallback can hide board-data read failures but is necessary for recovery. Chainshift calculation spans bands and must remain consistent with valid PHY ordering. Power fields are raw EEPROM bytes and depend on correct channel grouping.

## Test/Build Signals
Runtime signals include valid chip ID checks, correct default-bin fallback messages only when expected, initialized MAC address, correct per-band 2/5/6 GHz capability flags, sane antenna/chain masks, and expected target power by channel group.
