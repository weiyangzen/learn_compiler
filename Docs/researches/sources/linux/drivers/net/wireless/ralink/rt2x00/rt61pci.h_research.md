# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt61pci.h

## Purpose
This header is the hardware contract for the `rt61pci` Ralink rt2x00 PCI driver. It names supported PCI and RF chip identifiers, shared memory windows, register offsets, register bitfields, EEPROM layout, descriptor fields, and small packed hardware table structures used by the companion implementation.

## Important APIs/Data Structures
- Chip IDs: `RT2561s_PCI_ID`, `RT2561_PCI_ID`, `RT2661_PCI_ID`, and RF IDs `RF5225`, `RF5325`, `RF2527`, `RF2529`.
- Register geometry: `CSR_REG_BASE/SIZE`, `EEPROM_BASE/SIZE`, `BBP_BASE/SIZE`, `RF_BASE/SIZE`, and `NUM_TX_QUEUES`.
- Hardware key tables: `SHARED_KEY_ENTRY()`, `PAIRWISE_KEY_ENTRY()`, `PAIRWISE_TA_ENTRY()`, `struct hw_key_entry`, and `struct hw_pairwise_ta_entry`.
- Major register families: MCU/host command registers, MAC CSRs, TX/RX CSRs, PHY/BBP/RF registers, security registers, STA counters, QOS/AC registers, EEPROM fields, BBP fields, RF fields, and TX/RX descriptor bitfields.

## Control Flow
The file has no executable control flow. Runtime code includes this header and drives control by reading and writing the named register offsets with `FIELD32()` and `FIELD16()` masks, using memory table macros to compute hardware addresses, and decoding descriptor words through the declared bitfields.

## Dependencies
The header depends on rt2x00 common field macros such as `FIELD32()` and `FIELD16()` and kernel integer types such as `u8`. It is designed to be included from rt61pci implementation code that already includes the rt2x00 support headers.

## Integration Points
- rt61pci probe/configuration code uses chip and RF constants to validate EEPROM/MAC revision data.
- Debugfs/register dump support uses the register base and size constants.
- Encryption configuration uses the packed key-entry structs and key-table address macros.
- Beacon, RX, TX, and QoS paths use the descriptor and queue register definitions.

## Risks
- Register offsets and bit masks are hardware ABI: a typo can produce silent device misconfiguration.
- The packed key-table structs must remain exactly sized for hardware memory slots.
- The header duplicates many concepts with `rt73usb.h` but has PCI-specific addresses, so cross-copying definitions can introduce bus-specific bugs.
- Descriptor field changes require coordinated updates in descriptor encode/decode paths.

## Test/Build Signals
- Build coverage comes from compiling the `rt61pci` driver and any debugfs paths that reference CSR/EEPROM/BBP/RF geometry.
- Runtime smoke signals are successful PCI probe, firmware/MCU readiness, beacon generation, TX/RX traffic, hardware crypto setup, and accurate RSSI conversion.
- Sparse or compiler errors would catch missing types/macros; most offset or mask errors require hardware testing.
