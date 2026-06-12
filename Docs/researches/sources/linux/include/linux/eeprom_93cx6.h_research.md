# Research: sources/linux/include/linux/eeprom_93cx6.h

## Purpose
This header defines the software bit-banging interface for 93cx6-family serial EEPROMs.

## Important APIs/data structures
- Width and opcode constants define supported EEPROM addressing and commands for read, write, erase, write-disable, and write-enable operations.
- `struct eeprom_93cx6` carries driver-private data, register read/write callbacks, EEPROM width, quirks, drive-data state, and bit fields for data input/output, clock, and chip select.
- Read APIs include `eeprom_93cx6_read()`, `eeprom_93cx6_multiread()`, `eeprom_93cx6_readb()`, and `eeprom_93cx6_multireadb()`.
- Write control APIs include `eeprom_93cx6_wren()` and `eeprom_93cx6_write()`.
- `has_quirk_extra_read_cycle()` checks `PCI_EEPROM_QUIRK_EXTRA_READ_CYCLE`.

## Control flow
Drivers provide callbacks that read and write controller register bits through `struct eeprom_93cx6`. The EEPROM helper functions toggle chip select, clock, data direction/output, and opcodes to read or write words/bytes. Write flows enable writes before programming and can disable them afterward.

## Dependencies
The header depends on `linux/bits.h`, endian integer types for multiread output, and `bool`.

## Integration points
It integrates network/wireless or PCI drivers with common 93c46/93c56/93c66/93c86 EEPROM access logic while leaving register I/O controller-specific.

## Risks
Callback implementations must correctly reflect and drive hardware bits. Wrong width/opcode selection addresses the wrong EEPROM cells. The extra-read-cycle quirk must be set for devices that require it or reads may shift data incorrectly.

## Test/build signals
Build coverage comes from drivers using the helper. Runtime signals include stable EEPROM reads, correct byte/word ordering, successful write-enable/write operations where supported, and correct behavior on devices needing the extra read cycle.
