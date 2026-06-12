# Research: sources/linux/drivers/net/wireless/intersil/p54/eeprom.c

## Purpose
This file parses Prism54 EEPROM/PDA data and converts calibration, channel, regulatory, RSSI, power-limit, and PA curve information into mac80211/wiphy state used by the p54 driver.

## Important APIs/data structures
Public APIs are `p54_parse_eeprom()`, `p54_read_eeprom()`, and exported `p54_rssi_find()`. Important local structures are `struct p54_channel_entry`, `struct p54_channel_list`, `struct p54_cal_database`, PDA structs from `eeprom.h`, and mac80211 `struct ieee80211_supported_band`, `struct ieee80211_channel`, and `struct survey_info`. Static rate tables `p54_bgrates` and `p54_arates` provide 2.4 GHz and 5 GHz legacy rates.

## Control flow
`p54_parse_eeprom()` walks PDA entries after the EEPROM wrapper, validates each entry's bounds, updates CRC state, and handles recognized PDR codes. It extracts the MAC address, output power limits, PA curve data, IQ auto-calibration, default country, interface/synth information, hardware version, RSSI calibration, and custom database wrappers. On `PDR_END`, it verifies the CRC and then checks that required synth/calibration databases are present.

After validation, the parser derives the RF frontend, generates channel lists from IQ calibration, output limits, and curve data, installs supported bands on the wiphy unless disabled by synth flags, sets diversity masks, randomizes an invalid MAC address, initializes the current RSSI conversion, and logs hardware identity. `p54_read_eeprom()` downloads EEPROM chunks through firmware control requests, then calls `p54_parse_eeprom()`.

## Dependencies
The file depends on firmware I/O (`p54_download_eeprom()`), p54 shared state (`struct p54_common`), PDA definitions from `eeprom.h`, LMAC definitions from `lmac.h`, mac80211/wiphy APIs, CRC-CCITT, sorting helpers, allocation helpers, and regulatory hints.

## Integration points
PCI and SPI front ends call EEPROM parsing during probe/firmware setup before registering the common mac80211 hardware. The generated bands, survey array, calibration databases, RSSI conversion, and RF frontend fields are later consumed by scan/channel setup in `fwio.c` and runtime configuration in `main.c`.

## Risks
The parser handles packed firmware/EEPROM data and must validate lengths carefully to avoid out-of-bounds reads. Calibration databases have several legacy and custom formats, and wrong conversions can disable channels or set unsafe power values. Channel generation requires matching calibration, power, and curve entries; partial EEPROM damage can silently reduce supported bands. Error cleanup must free all partially allocated calibration structures.

## Test/build signals
Build signals include `CONFIG_P54_COMMON` with `CRC_CCITT`. Runtime signals include EEPROM checksum success/failure, "not all required entries" errors, band disable messages, MAC/RF identity logs, and successful registration with populated wiphy bands. Hardware or fixture testing should exercise both direct EEPROM download and SPI firmware-file EEPROM paths.
