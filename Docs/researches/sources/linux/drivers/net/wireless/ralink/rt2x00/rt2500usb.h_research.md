# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2500usb.h

## Purpose

`rt2500usb.h` defines the hardware-facing constants for the rt2500usb RT2570 USB wireless driver. It maps 16-bit USB CSR registers, BBP/RF indirect access fields, EEPROM layout, DMA descriptor formats, RF identifiers, revision constants, queue count, register-space sizes, and TX power conversion rules used by `rt2500usb.c`.

The header is a declarative register and descriptor ABI. It contains no functions, but it controls how the implementation reads/writes the USB device and how transmitted and received frames are described.

## Important APIs and Data Structures

- RF/chip definitions: `RF2522`, `RF2523`, `RF2524`, `RF2525`, `RF2525E`, `RF5222`, and `RT2570_VERSION_B/C/D`.
- Register-space constants: `CSR_REG_BASE` is `0x0400`, `CSR_REG_SIZE` is `0x0100`, EEPROM size is `0x006e`, BBP size is `0x0060`, RF size is `0x0010`, and `NUM_TX_QUEUES` is 2.
- MAC CSRs:
  - `MAC_CSR0` through `MAC_CSR22` cover revision, reset/host-ready, station/BSSID addresses, frame length, timers, power state, autowake, GPIO, LEDs, and collision window.
- TX/RX CSRs:
  - `TXRX_CSR0` controls cipher algorithm, IV offset, and valid key bits.
  - `TXRX_CSR1` controls ACK timeout, TSF offset, and automatic sequence handling.
  - `TXRX_CSR2` contains RX filter/drop bits.
  - `TXRX_CSR3` through `TXRX_CSR21` cover BBP IDs, ACK/CTS timing, auto responder, synchronization, beacon interval, and beacon preload.
- Security key region:
  - `SEC_CSR0` through `SEC_CSR31` hold four shared key slots.
  - `KEY_ENTRY(idx)` computes a slot offset.
- PHY/BBP/RF:
  - `PHY_CSR7`/`PHY_CSR8` define indirect BBP data, register id, read control, and busy bit.
  - `PHY_CSR9`/`PHY_CSR10` define RF serial programming value, bit count, IF select, PLL status, and busy bit.
  - `BBP_R2_*`, `BBP_R14_*`, `RF1_TUNER`, `RF3_TUNER`, and `RF3_TXPOWER` support antenna and RF power programming.
- EEPROM layout:
  - MAC address words, antenna config, NIC config, geography, BBP override table, TX power table, BBP tuning words, VGC/R17 tuning, and RSSI offset.
- DMA descriptors:
  - `TXD_DESC_SIZE` is five 32-bit words; `RXD_DESC_SIZE` is four 32-bit words.
  - TX fields cover packet id, retry, fragment/ACK/timestamp/OFDM/new-sequence flags, IFS, length, cipher, key id, IV offset, AIFS/CW, PLCP, IV, and EIV.
  - RX fields cover destination class, BSS match, CRC/PHY/cipher errors, length, RSSI, signal, IV, and EIV.
- TX power helpers: `TXPOWER_FROM_DEV()` and `TXPOWER_TO_DEV()` validate values against 0..31 with default 24.

## Control Flow

Consumers use this header through a predictable hardware sequence:

1. Probe reads `MAC_CSR0` and EEPROM words to validate RT2570 revision, RF type, MAC address, antenna defaults, rfkill capability, LED mode, and RSSI/tuning data.
2. Radio initialization resets `MAC_CSR1`, disables RX through `TXRX_CSR2`, configures BBP ID registers, sets synchronization/beacon registers, wakes the device through `MAC_CSR17`, and marks host ready.
3. BBP/RF programming waits on `PHY_CSR8_BUSY` or `PHY_CSR10_RF_BUSY`, then writes register IDs and data through the indirect PHY CSRs.
4. Runtime configuration writes RX filter bits, TSF/beacon fields, MAC/BSSID words, ERP timing, antenna fields, RF channel values, TX power, and power-save autowake.
5. TX setup writes the `TXD_*` fields into skb descriptor space before USB submission.
6. RX completion decodes the `RXD_*` fields appended to the frame to produce rt2x00/mac80211 receive metadata.

## Dependencies

- Depends on rt2x00 bitfield macros `FIELD16`, `FIELD32`, and `FIELD8`.
- Descriptor sizes reference Linux endian type `__le32`.
- Intended for 16-bit CSR reads/writes over USB vendor requests, unlike the PCI header's 32-bit CSR map.
- Shared rt2x00 concepts referenced by field names include cipher IDs, antenna constants, PLCP fields, RSSI calibration, and mac80211 TX power.

## Integration Points

- `rt2500usb.c` uses nearly every major group: register access, EEPROM validation, channel/RF programming, key setup, LED/rfkill handling, power-save, queue start/stop, TX descriptor writing, RX descriptor decoding, and debugfs exposure.
- Debugfs uses base/size constants to expose CSR, EEPROM, BBP, and RF windows.
- mac80211 and rt2x00lib behavior is shaped by the descriptor and filter fields, especially hardware crypto, RX status, signal conversion, and beaconing.
- EEPROM constants connect persistent calibration data to runtime defaults for antenna, TX power, BBP tuning, RSSI offset, and RF type.

## Risks

- CSR offsets are 16-bit USB register offsets. Mixing them with PCI/RT2800 32-bit offsets would access the wrong hardware locations.
- `RF2525E` is `0x0005` here, not the same value as in the PCI RT2560 header.
- Key control stores valid key bits in `TXRX_CSR0_KEY_ID`; treating it as a simple index rather than a bitmask can break hardware crypto.
- Some constants use unusual spelling/casing inherited from hardware docs, such as `0X0408` and `0X04A4`; cosmetic changes risk introducing numeric mistakes.
- Descriptor size and layout are specific to RT2570 USB. Using PCI descriptor expectations would misalign IV/EIV and RX status parsing.
- The BBP/RF indirect access registers are busy-bit controlled. Code that uses these fields without polling can race hardware.

## Test and Build Signals

- The header itself is validated through compilation of `rt2500usb.c`.
- Debugfs register window sizes should match CSR/EEPROM/BBP/RF constants when enabled.
- Hardware probe should correctly read MAC address, RF type, and RT2570 revision using the EEPROM and CSR definitions.
- TX/RX traffic tests validate descriptor bitfields, signal/RSSI extraction, cipher status, and frame length handling.
- RF channel switching, antenna changes, power-save, LED, rfkill, and hardware crypto tests exercise the most important register definitions.
