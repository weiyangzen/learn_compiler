# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2400pci.h

## Purpose
`rt2400pci.h` defines the RT2400/RT2460 hardware constants consumed by `rt2400pci.c`: RF IDs, register offsets, bit fields, EEPROM layout, descriptor formats, and TX power conversion macros.

## Important APIs/data structures
- RF and signal constants: `RF2420`, `RF2421`, and `DEFAULT_RSSI_OFFSET`.
- Layout constants: CSR, EEPROM, BBP, and RF base/size values plus `NUM_TX_QUEUES`.
- CSR field definitions cover system control, MAC/BSSID, interrupts, timing, TX/RX control, EEPROM, power, BBP/RF indirect access, LED, GPIO, beacon, and TSF registers.
- EEPROM definitions describe MAC address words, antenna configuration, BBP overrides, and TX power table.
- DMA descriptor definitions define TXD/RXD sizes and per-word field masks for ownership, buffer DMA address, frame length, PLCP data, RSSI, errors, and timestamp fields.
- TX power macros: `MIN_TXPOWER`, `MAX_TXPOWER`, `DEFAULT_TXPOWER`, `TXPOWER_FROM_DEV()`, and `TXPOWER_TO_DEV()`.

## Control flow
This header has no executable control flow. It enables `rt2400pci.c` to use `rt2x00_get_field*()` and `rt2x00_set_field*()` with named masks rather than literal bit operations.

## Dependencies
The file depends on rt2x00 field macros such as `FIELD32`, `FIELD16`, and `FIELD8`, plus kernel fixed-width and endian types through the including C file. It is specific to the RT2400 PCI hardware register map.

## Integration points
- `rt2400pci.c` includes this header for every register and descriptor access.
- The rt2x00 debugfs table uses the base and size constants to expose CSR, EEPROM, BBP, and RF regions.
- EEPROM parsing, RF channel programming, interrupt handling, queue initialization, and descriptor fill/read paths all rely on these masks.

## Risks
- A wrong bit mask can cause silent hardware misconfiguration, especially in interrupt masks, DMA descriptor ownership, EEPROM access, and power-state fields.
- TX power conversion is intentionally reversed for this chipset; reusing logic from other rt2x00 drivers would produce wrong output power.
- Register comments and field names are part of driver maintainability; drift from hardware behavior makes debugging difficult.

## Test/build signals
- Build coverage confirms all field names used by `rt2400pci.c` exist.
- Hardware tests should validate interrupt enable/disable, descriptor ownership handoff, EEPROM reads, BBP/RF programming, and TX power changes.
- Static checks can catch duplicate or unused defines, but functional confidence requires RT2400 hardware probing and traffic tests.
