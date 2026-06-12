# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2500pci.h

## Purpose

`rt2500pci.h` is the hardware contract for the rt2x00 PCI driver variant that supports the RT2560 chipset. It defines RF identifiers, chipset revisions, memory/register layout sizes, control/status register offsets, EEPROM word layout, BBP/RF bit fields, DMA descriptor formats, and TX power conversion helpers used by the companion rt2500pci implementation.

The file contains no executable functions. Its purpose is to give the driver stable symbolic names for MMIO registers, descriptor words, EEPROM calibration data, and bit fields so the C implementation can use the generic rt2x00 bitfield helpers instead of hard-coded masks.

## Important APIs and Data Structures

- RF/chip definitions: `RF2522`, `RF2523`, `RF2524`, `RF2525`, `RF2525E`, `RF5222`, and RT2560 revisions B/C/D identify supported radio front ends and ASIC revisions.
- Register layout constants: `CSR_REG_BASE`, `CSR_REG_SIZE`, `EEPROM_SIZE`, `BBP_SIZE`, `RF_SIZE`, and `NUM_TX_QUEUES` define the debugfs/probe-visible address spaces and queue count.
- CSR groups:
  - `CSR0` through `CSR22` cover revision, reset/host-ready state, station/BSSID addresses, interrupts, frame length, contention/backoff, TSF/beacon timing, EEPROM access, and wakeup control.
  - `TXCSR*`, `RXCSR*`, `ARCSR*`, `MACCSR*`, `PWRCSR*`, `BBPCSR`, `RFCSR`, `LEDCSR`, `GPIOCSR`, and multicast/UART/debug registers cover transmit/receive DMA, PLCP/autoresponder setup, power state, indirect BBP/RF access, LEDs, GPIO, and peripheral/debug functions.
- BBP/RF fields: `BBP_R2_*`, `BBP_R14_*`, `BBP_R70_JAPAN_FILTER`, `RF1_TUNER`, `RF3_TUNER`, and `RF3_TXPOWER` describe fields used for antenna selection, IQ flipping, regional filtering, tuner state, and TX power.
- EEPROM layout: `EEPROM_MAC_ADDR_*`, `EEPROM_ANTENNA`, `EEPROM_NIC`, `EEPROM_GEOGRAPHY`, `EEPROM_BBP_START`, `EEPROM_TXPOWER_START`, and `EEPROM_CALIBRATE_OFFSET` define persisted device identity and calibration words.
- DMA descriptors:
  - `TXD_DESC_SIZE` and `RXD_DESC_SIZE` are both eleven 32-bit words.
  - `TXD_W0` through `TXD_W10` describe ownership, validity, retry/ACK/fragment flags, PLCP values, IV/EIV, inline key words, RTS, and rate.
  - `RXD_W0` through `RXD_W10` describe ownership, destination class, BSS match, CRC/PHY/cipher errors, length, RSSI/signal, IV/EIV, key words, and drop state.
- TX power helpers: `TXPOWER_FROM_DEV()` clamps invalid EEPROM power to `DEFAULT_TXPOWER`; `TXPOWER_TO_DEV()` clamps mac80211 power requests into device range.

## Control Flow

This header participates in driver flow as a declarative map:

1. Probe reads `CSR0`/EEPROM words to identify the RT2560 revision, RF type, MAC address, antenna defaults, and RSSI offset.
2. Initialization writes reset, DMA, timing, MAC, BBP, RF, LED, and GPIO registers using the offsets and field masks defined here.
3. Runtime configuration updates address registers, filter bits, beacon/TSF fields, power-state fields, and RF/BBP antenna/power fields.
4. TX path fills `TXD_*` descriptor fields before handing DMA ownership to the NIC.
5. RX path reads `RXD_*` descriptor fields after DMA completion to derive frame status, length, signal, cipher status, and error flags.
6. Statistics and link tuning read counter registers such as `CNT0` and `CNT3`.

Because all flow is implemented elsewhere, correctness depends on matching the implementation's read/write sizes and field helpers to this header's `FIELD32`/`FIELD16`/`FIELD8` declarations.

## Dependencies

- Depends on rt2x00 field macros such as `FIELD32`, `FIELD16`, and `FIELD8`, plus generic helpers that understand those field descriptors.
- Descriptor constants use kernel endian types such as `__le32`.
- Register definitions assume PCI/MMIO register access, DMA ring setup, and EEPROM bit-banging handled by the rt2500pci implementation and rt2x00 core.
- EEPROM and descriptor names are aligned with shared rt2x00 concepts: antenna selection, cipher algorithms, PLCP metadata, RSSI offsets, and mac80211 TX power.

## Integration Points

- The rt2500pci driver uses these offsets in its register accessors, queue setup, device-state transitions, configuration callbacks, and descriptor read/write logic.
- rt2x00 debugfs can expose CSR, EEPROM, BBP, and RF spaces using the base/size constants.
- mac80211-facing behavior is indirectly affected by descriptor fields, filter masks, RSSI conversion, antenna capability data, and TX power conversion.
- Hardware crypto configuration depends on security registers and descriptor key/IV/cipher fields.
- RF channel and antenna programming depends on RF IDs and BBP/RF masks defined here.

## Risks

- Many register and descriptor fields are hardware ABI. A wrong offset, field width, or bit polarity can break probe, DMA, radio state, or packet status parsing.
- `RF2525E` is `0x0004` here, while the USB variant uses a different numeric value. Shared code must not assume identical RF enum values across these headers.
- Interrupt source and mask registers use write-one-to-clear and write-one-to-mask semantics. Confusing source and mask behavior can lose interrupts or disable needed events.
- Descriptor ownership/validity fields are DMA synchronization boundaries; incorrect use can race the NIC or corrupt frames.
- EEPROM defaults and TX power clamping hide invalid calibration data, but incorrect fallback values can reduce range, violate power expectations, or harm link quality.
- Some documented names contain historical misspellings such as `TRESHOLD` and `LENTH`; renaming them would break source compatibility.

## Test and Build Signals

- A compile build of the rt2500pci module is the first signal because this file is macro-only and type-checked only through consumers.
- Sparse/endian builds can catch misuse of `__le32` descriptor buffers and field helper types in implementation code.
- Runtime probe should identify RT2560 revision, RF type, EEPROM size, and MAC address without invalid-chipset errors.
- TX/RX smoke tests should confirm DMA descriptors, ACK status, RSSI, CRC/PLCP error reporting, and queue operation.
- Hardware crypto, beaconing, rfkill/GPIO, LEDs, power-save, and channel/TX power tests exercise the highest-risk register groups.
