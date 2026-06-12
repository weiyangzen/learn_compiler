# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.c

## Purpose
Shared EEPROM/eFUSE utility implementation. It reads 16-byte eFUSE blocks, copies EEPROM fields, parses broad hardware capabilities, and derives PA/LNA/RSSI gain helpers.

## Important APIs/Data Structures
Important APIs are `mt76x02_get_efuse_data`, `mt76x02_eeprom_copy`, `mt76x02_eeprom_parse_hw_cap`, `mt76x02_ext_pa_enabled`, `mt76x02_get_rx_gain`, and `mt76x02_get_lna_gain`. It uses `MT_EFUSE_CTRL`, `MT_EFUSE_DATA`, and EEPROM field offsets from the header.

## Control Flow
eFUSE reads program address/mode/kick bits, poll completion, return all-0xff for empty blocks, or copy four data registers into the output buffer. Capability parsing maps board type to 2GHz/5GHz flags. Gain helpers read EEPROM words, normalize invalid LNA values, and select band/channel-specific LNA gain.

## Dependencies
Depends on shared register accessors, unaligned little-endian helpers, mt76 EEPROM storage, and field definitions from `mt76x02_eeprom.h`.

## Integration Points
Used by mt76x2 EEPROM load/merge logic, mt76x2 PHY gain setup, PCI firmware configuration, and mt76x0/mt76x2 hardware capability setup.

## Risks
eFUSE timeout or incomplete block handling can prevent device initialization. Invalid field defaults are normalized in some paths but not all consumers; callers must respect EEPROM size checks.

## Test/Build Signals
Build requires register and EEPROM field definitions. Runtime signals are successful EEPROM/OTP reads, correct band capability exposure, and calibrated RSSI/LNA behavior after channel changes.
