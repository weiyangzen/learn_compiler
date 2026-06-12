# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_eeprom.h

## Purpose
Shared EEPROM map and helper declarations for mt76x02 chip families. It centralizes field offsets, bit definitions, validity/sign-extension helpers, and EEPROM/efuse API prototypes.

## Important APIs/Data Structures
Defines `enum mt76x02_eeprom_field`, NIC configuration masks, eFUSE usage map size, read modes, board-type constants, and inline helpers `mt76x02_field_valid`, `mt76x02_sign_extend`, `mt76x02_sign_extend_optional`, `mt76x02_rate_power_val`, and `mt76x02_eeprom_get`.

## Control Flow
There is no top-level control flow. Consumers use the inline accessors to interpret raw EEPROM bytes and call the declared functions for eFUSE reads, RX gain extraction, PA detection, capability parsing, and bounded field copies.

## Dependencies
Depends on the common mt76x02 header, unaligned little-endian access from included kernel headers, cfg80211 band/channel types, and bitfield macros.

## Integration Points
Used by mt76x2 EEPROM, MCU, init, and PHY code as the common EEPROM contract. It also underpins hardware capability parsing and power/gain calibration across bus variants.

## Risks
Offsets and sign-extension semantics are hardware ABI. Changing them risks wrong MAC address, channel capability, transmit power, RSSI offsets, or external PA/LNA decisions.

## Test/Build Signals
Compile coverage comes from every EEPROM/PHY/MCU consumer. Runtime signals include valid EEPROM checks, sane txpower/rate tables, and expected band capability registration.
