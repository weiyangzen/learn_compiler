# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt61pci.c

## Purpose
`rt61pci.c` is the chip-specific PCI/MMIO driver for Ralink RT2561, RT2561s, and RT2661 devices. It implements register access to BBP/RF/MCU blocks, EEPROM validation, firmware loading, hardware configuration, link tuning, queue/ring programming, descriptor formatting, RX/TX status decoding, interrupt tasklets, mac80211 operations, rt2x00lib operations, PCI id matching, and module registration.

## Important APIs/Data Structures
- Indirect access helpers `rt61pci_bbp_read/write()`, `rt61pci_rf_write()`, and `rt61pci_mcu_request()` use MMIO busy-bit polling.
- EEPROM/probe helpers `rt61pci_validate_eeprom()`, `rt61pci_init_eeprom()`, `rt61pci_probe_hw_mode()`, and `rt61pci_probe_hw()` derive chip, RF, antenna, LNA, LED, band, channel, and capability state.
- Firmware helpers choose one of `FIRMWARE_RT2561`, `FIRMWARE_RT2561s`, or `FIRMWARE_RT2661`, validate an 8192-byte image with CRC ITU-T, and load it into MCU memory.
- Queue and descriptor helpers include `rt61pci_queue_init()`, `rt61pci_init_queues()`, `rt61pci_get_entry_state()`, `rt61pci_clear_entry()`, `rt61pci_write_tx_desc()`, `rt61pci_write_beacon()`, `rt61pci_fill_rxdone()`, and `rt61pci_txdone()`.
- `rt61pci_mac80211_ops`, `rt61pci_rt2x00_ops`, and `rt61pci_ops` connect the chip driver to mac80211, rt2x00lib, MMIO, and PCI glue.

## Control Flow
PCI probe calls `rt2x00pci_probe()` with `rt61pci_ops`; the generic layer later invokes `rt61pci_probe_hw()`, which disables power saving, reads/repairs EEPROM defaults, initializes chip/RF capabilities, configures rfkill GPIO direction, builds hardware mode/channel metadata, and marks firmware/DMA/link-tuning capabilities. Radio enable programs DMA rings, core registers, and BBP defaults before enabling RX DMA. TX submission comes from the common queue layer; RT61 writes TXD words, sets DMA addresses for non-beacon frames, and writes word 0 last so hardware cannot consume a half-written descriptor. Interrupts read and clear source registers, schedule tasklets, mask active sources, and let tasklets process TX status, RX done, beacon done, or MCU autowake before re-enabling the relevant interrupt.

## Dependencies
The file depends on Linux PCI, module, delay, CRC ITU-T, EEPROM 93cx6, and mac80211 APIs. It includes `rt2x00.h`, `rt2x00mmio.h`, `rt2x00pci.h`, and `rt61pci.h`. It consumes common queue descriptors from `rt2x00queue.h`, register field helpers from `rt2x00reg.h`, and rt2x00lib facilities for firmware, beacons, LEDs, link tuning, RX/TX completion, and device registration.

## Integration Points
The common PCI layer owns bus setup and BAR mapping. The MMIO layer owns descriptor DMA allocation and IRQ registration. The queue layer prepares `txentry_desc` and queue entries; this chip driver converts them into RT61 TXD/RXD fields and ring registers. The mac80211 ops mostly reuse generic `rt2x00mac_*` callbacks, while `rt61pci_conf_tx()` adds WMM register programming and `rt61pci_get_tsf()` reads hardware TSF registers.

## Risks
Indirect BBP/RF/MCU access depends on busy bits clearing; timeouts can leave hardware partially configured. Firmware must be exactly 8192 bytes with a valid CRC, and load sequencing toggles MCU reset/bank bits in a strict order. TX status recovery reports missed entries as unknown and catches up, so lost FIFO entries degrade rate-control feedback. Beacon rewriting temporarily disables beacon generation and must restore global state. Hardware crypto is pairwise-only here; shared keys deliberately return `-EOPNOTSUPP`.

## Test/Build Signals
Build signals include `CONFIG_RT2X00_LIB_DEBUGFS` and `CONFIG_RT2X00_LIB_LEDS` branches, firmware declarations, PCI id table generation, and symbol links to common PCI/MMIO/queue/mac helpers. Runtime signals include successful EEPROM validation, supported RF chipset detection, firmware ready bit set, BBP ready check passing, RX/TX rings loaded with DMA addresses, interrupts re-enabled after tasklets, WMM register updates from `conf_tx`, and no repeated queue, firmware, or indirect-register errors.
