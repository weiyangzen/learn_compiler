# Research: sources/linux/drivers/net/wireless/intersil/p54/p54spi_eeprom.h

## Purpose
This header embeds a fallback/static EEPROM PDA image for the p54 SPI Prism54 path. It supplies calibration, regulatory, identity, and RF data as a byte array that another p54 SPI source can include when a device lacks usable external EEPROM contents or needs a canned PDA image.

## Important APIs/Data Structures
The only exported object in this file is `static unsigned char p54spi_eeprom[]`. The data is laid out as firmware PDA records: a wrapper magic, PDR records such as `PDR_MAC_ADDRESS`, `PDR_INTERFACE_LIST`, `PDR_COUNTRY_LIST`, `PDR_DEFAULT_COUNTRY`, `PDR_ANTENNA_GAIN`, custom RSSI approximation, PA calibration curve data, ZIF TX IQ calibration entries, and a terminating `PDR_END`.

## Control Flow
There is no executable control flow. Consumers include the header and pass or copy the array into the p54 EEPROM/PDA parser. The parser then interprets the record lengths, PDR ids, and payloads exactly as if they had been read from device EEPROM.

## Dependencies
The header depends only on inclusion by code that understands p54 PDA record formats. Its comments refer to structures and PDR ids defined elsewhere in the p54 stack, but this file itself declares no functions and includes no other headers.

## Integration Points
The SPI transport is the expected integration point. The embedded PDA image feeds the common p54 EEPROM parsing and calibration setup path, influencing MAC address defaults, country/channel data, RSSI conversion, antenna gain, PA calibration, and per-channel IQ calibration.

## Risks
The byte array is a binary firmware contract with little type checking. A wrong length, end marker, endian assumption, or calibration byte can make later EEPROM parsing reject the image or configure poor RF behavior. The hard-coded bogus MAC address must not leak into normal multi-device operation. Because the object is `static` in a header, including it in multiple translation units would create multiple private copies.

## Test/Build Signals
Build signal is that SPI p54 code including this header compiles without duplicate-symbol problems. Runtime signals are successful PDA parsing, sane channel/country tables, nonzero calibration data accepted by p54 common code, and absence of devices using the placeholder MAC address after real address assignment.
