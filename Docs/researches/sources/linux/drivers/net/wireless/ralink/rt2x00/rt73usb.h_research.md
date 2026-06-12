# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt73usb.h

## Purpose
This header defines the RT73 USB hardware interface used by `rt73usb.c`. It maps RT73 register offsets, bitfields, memory regions, EEPROM fields, firmware constants, RF channel layouts, and descriptor fields into symbolic names for the rt2x00 USB driver.

## Important APIs/Data Structures
- RF identifiers: `RF5226`, `RF2528`, `RF5225`, and `RF2527`.
- Firmware constants: `FIRMWARE_RT2571` and `FIRMWARE_IMAGE_BASE`.
- Register space constants: CSR, EEPROM, BBP, RF base/size values and `NUM_TX_QUEUES`.
- Hardware memory helpers: security key table bases, `SHARED_KEY_ENTRY()`, `PAIRWISE_KEY_ENTRY()`, `PAIRWISE_TA_ENTRY()`, and beacon memory via `HW_BEACON_OFFSET()`.
- Packed security structs: `struct hw_key_entry` and `struct hw_pairwise_ta_entry`.
- Register groups: MAC CSRs, TXRX CSRs, PHY CSRs, security CSRs, STA counters, QOS CSRs, BBP fields, EEPROM fields, RF fields, and TX/RX descriptor fields.

## Control Flow
The file has no executable flow. It supplies constants used by the implementation to sequence firmware upload, MAC/BBP/RF setup, key programming, queue start/stop, descriptor encode/decode, and EEPROM parsing.

## Dependencies
It requires rt2x00 field helpers (`FIELD8`, `FIELD16`, `FIELD32`) and kernel integer types, typically supplied by including rt2x00 core headers before this header.

## Integration Points
- `rt73usb.c` uses nearly every register and descriptor definition here.
- Debugfs uses the register-space size constants for CSR/EEPROM/BBP/RF views.
- Firmware code uses the firmware name and image base.
- mac80211 key handling maps onto the hardware security table structs and SEC CSR bits.

## Risks
- RT73 USB memory offsets differ from related PCI devices, especially beacon base addresses, so shared-looking definitions must stay bus-specific.
- Packed struct size and descriptor field masks are hardware-visible and cannot change casually.
- EEPROM field definitions drive capability detection; bad masks can select the wrong RF, antenna, or LED behavior.
- Register definitions provide little compile-time validation beyond type syntax.

## Test/Build Signals
- Compile the RT73 USB driver and optional debugfs code to validate symbol use.
- Hardware validation should cover firmware load, EEPROM-derived capabilities, channel changes, TX/RX descriptors, beacon memory, and encryption table programming.
