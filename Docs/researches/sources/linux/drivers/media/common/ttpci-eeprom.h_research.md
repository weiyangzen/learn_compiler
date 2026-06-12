# Research: sources/linux/drivers/media/common/ttpci-eeprom.h

## Purpose
`ttpci-eeprom.h` exposes the Technotrend PCI EEPROM MAC decode/read helpers to DVB card drivers. It is a small public header for the implementation in `ttpci-eeprom.c`.

## Important APIs/Data Structures
The header declares `ttpci_eeprom_decode_mac(u8 *decodedMAC, u8 *encodedMAC)` and `ttpci_eeprom_parse_mac(struct i2c_adapter *adapter, u8 *propsed_mac)`. It includes Linux fixed-width types and I2C adapter declarations.

## Control Flow
The header itself has no control flow. Its declarations support two caller flows: decode an already-read 20-byte encoded MAC buffer, or ask the helper to read from an I2C EEPROM and fill a proposed six-byte MAC.

## Dependencies
It depends on `<linux/types.h>` and `<linux/i2c.h>`. Callers also depend on the implementation module exporting the matching symbols.

## Integration Points
DVB PCI card drivers include this header when they need to assign network MAC addresses from onboard EEPROMs. The parser integrates with Linux I2C adapters, while the decode helper can be used with nonstandard read mechanisms.

## Risks
The parameter name `propsed_mac` is misspelled in the prototype, harmless for C ABI but a maintenance signal. The header does not document buffer sizes, so callers must know that encoded input is 20 bytes and decoded output/proposed MAC is 6 bytes.

## Test/Build Signals
Build signals include users compiling without implicit declarations and resolving the two exported symbols. Runtime signals depend on `ttpci-eeprom.c`: valid decoded MACs for known EEPROM data and zeroed MACs on parse failure.
