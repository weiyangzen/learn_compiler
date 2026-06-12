# Research: sources/linux/drivers/net/wireless/intersil/p54/eeprom.h

## Purpose
This header defines Prism54 EEPROM/PDA record layouts and PDR code constants used by the EEPROM parser.

## Important APIs/data structures
Key structures include `struct pda_entry`, `struct eeprom_pda_wrap`, `struct p54_iq_autocal_entry`, `struct pda_iq_autocal_entry`, output-limit structs for normal and Longbow frontends, PA curve sample/database structs, RSSI calibration structs, `struct pda_country`, `struct pda_antenna_gain`, and `struct pda_custom_wrapper`.

The header enumerates PDR codes for common identity records, MAC address, channel settings, interface records, country data, antenna gain, calibration data, custom p54 extensions, interface roles, country certificate flags, and synth/frontend capability masks.

## Control flow
There is no executable flow. `eeprom.c` interprets EEPROM records by reading `struct pda_entry` headers, switching on PDR codes, and casting `data[]` to the matching packed structures declared here.

## Dependencies
The header depends on Linux endian types and flexible-array layout conventions. It is consumed by p54 EEPROM parsing and firmware I/O code.

## Integration points
The definitions connect raw EEPROM bytes to p54 runtime fields such as `rxhw`, channel lists, calibration databases, regulatory hints, MAC address, and diversity masks. SPI fallback EEPROM data and PCI-downloaded EEPROM data use the same ABI.

## Risks
These packed structures reflect device data formats. Changing field size, packing, or PDR values breaks parsing of existing EEPROM images. Several PDRs are obsolete or custom, so parser behavior must remain tolerant of unknown records while strict about record bounds.

## Test/build signals
Build signals are successful compilation of `eeprom.c` and SPI fallback EEPROM support. Runtime signals are correct parsing of real EEPROM/PDA images, CRC verification, and expected channel/RF capability discovery.
