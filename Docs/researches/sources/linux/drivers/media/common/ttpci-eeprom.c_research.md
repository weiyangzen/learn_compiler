# Research: sources/linux/drivers/media/common/ttpci-eeprom.c

## Purpose
`ttpci-eeprom.c` reads and decodes the encoded MAC address stored in Technotrend/Siemens/Hauppauge PCI DVB card EEPROMs. It exports helpers for callers that already have encoded bytes and for callers that need to fetch them over I2C.

## Important APIs/Data Structures
Exported functions are `ttpci_eeprom_decode_mac(u8 *decodedMAC, u8 *encodedMAC)` and `ttpci_eeprom_parse_mac(struct i2c_adapter *adapter, u8 *proposed_mac)`. Internal helpers are `check_mac_tt()` for signature/CRC validation, `getmac_tt()` for decode plus validation, and `ttpci_eeprom_read_encodedMAC()` for the two-message I2C read from EEPROM address `0x50` starting at offset `0xcc`.

## Control Flow
The decode path copies 20 encoded bytes, XORs them with a fixed 20-byte mask, compacts ten 16-bit pairs using a shift encoded in the high bits, validates the result with `check_mac_tt()`, and maps selected decoded bytes into a six-byte Ethernet address. The parse path reads the encoded bytes via `i2c_transfer()`, decodes them, zeroes the proposed address on read or signature failure, and copies/logs the MAC on success.

## Dependencies
The file depends on Linux I2C, module, string, errno, and Ethernet helper APIs. It includes `ttpci-eeprom.h` for exported prototypes and uses `eth_zero_addr()` plus `%pM` MAC formatting.

## Integration Points
PCI DVB card drivers call `ttpci_eeprom_parse_mac()` during device setup to populate the network MAC used by DVB networking. Other code can call `ttpci_eeprom_decode_mac()` directly when EEPROM bytes were obtained by another path. The symbols are exported for module consumers.

## Risks
The EEPROM address and offset are fixed for this card family; using the parser on incompatible hardware returns `-ENODEV` or decodes invalid data. `dprintk` is currently compiled to `printk`, making failures and successes noisy. Decode logic is byte-order and bit-shift sensitive; small changes can break signature validation or produce swapped MAC bytes.

## Test/Build Signals
Build signals include successful module compilation and exported symbols matching `ttpci-eeprom.h`. Runtime signals include `i2c_transfer()` returning exactly two messages, valid signature check, nonzero proposed MAC on success, zeroed MAC on failure, and correct `%pM` logging for known EEPROM fixtures.
