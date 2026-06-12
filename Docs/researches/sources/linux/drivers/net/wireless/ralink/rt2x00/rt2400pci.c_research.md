# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2400pci.c

## Purpose
`rt2400pci.c` is the device-specific rt2x00 PCI/PCMCIA driver for the Ralink RT2460/RT2400 family. It programs BBP/RF registers, reads EEPROM, initializes queues and device registers, handles interrupts/tasklets, translates mac80211 operations into hardware configuration, and registers the PCI driver.

## Important APIs/data structures
- Register access helpers: `rt2400pci_bbp_read()`, `rt2400pci_bbp_write()`, `rt2400pci_rf_write()`, and EEPROM bit-bang callbacks.
- Optional debugfs/LED hooks expose CSR/EEPROM/BBP/RF access and LED state.
- Configuration callbacks: filter, interface, ERP, antenna, channel, txpower, retry limit, power save, contention-window, and generic `rt2400pci_config()`.
- Queue and descriptor callbacks: start/kick/stop queue, entry ownership, clear entry, queue init, `rt2400pci_write_tx_desc()`, `rt2400pci_write_beacon()`, and `rt2400pci_fill_rxdone()`.
- Hardware lifecycle: `rt2400pci_init_queues()`, `rt2400pci_init_registers()`, `rt2400pci_init_bbp()`, `rt2400pci_enable_radio()`, `rt2400pci_disable_radio()`, and state/IRQ toggling.
- Probe/ops tables: `rt2400pci_probe_hw()`, `rt2400pci_mac80211_ops`, `rt2400pci_rt2x00_ops`, `rt2400pci_ops`, `rt2400pci_device_table`, and `rt2400pci_driver`.

## Control flow
PCI probe calls `rt2x00pci_probe()` with `rt2400pci_ops`. The rt2x00 core invokes `probe_hw`, which validates EEPROM, initializes chip/antenna/capability state, configures GPIO rfkill polling, builds 2.4 GHz CCK channel information, and sets DMA/ATIM/SW sequence requirements. Radio enable initializes queue base registers, hardware registers, and BBP defaults. Runtime TX fills DMA descriptors with buffer, PLCP, ownership, and flags, then queue kick registers notify hardware. RX and TX completion interrupts are acknowledged in `rt2400pci_interrupt()`, masked, and deferred to tasklets which drain queues and re-enable interrupts.

## Dependencies
The file includes Linux delay, ethernet, module, PCI, EEPROM 93cx6, and slab headers plus `rt2x00.h`, `rt2x00mmio.h`, `rt2x00pci.h`, and `rt2400pci.h`. It depends on the rt2x00 core for queue management, mac80211 operation wrappers, DMA descriptor helpers, register field helpers, rfkill, debugfs, LED, and PCI power-management support.

## Integration points
- Kconfig symbol `RT2400PCI` and the rt2x00 Makefile build this file as `rt2400pci`.
- The PCI ID table binds vendor `0x1814`, device `0x0101`.
- mac80211 interacts through `rt2400pci_mac80211_ops`; the rt2x00 core interacts through `rt2400pci_rt2x00_ops`.
- Hardware register definitions and descriptor fields come from `rt2400pci.h`.

## Risks
- BBP/RF indirect access depends on busy-bit polling under `csr_mutex`; timeout or wrong register definitions can corrupt hardware setup.
- Interrupt handling masks sources before tasklet processing; missing re-enable paths can stall TX/RX.
- Descriptor word 0 must be written last to avoid device ownership races.
- EEPROM validation rejects all-ones antenna data, so devices with damaged EEPROM fail probe.
- List/queue sizes and register constants are tightly coupled to RT2460 hardware.

## Test/build signals
- Build with `CONFIG_RT2400PCI=m` should produce `rt2400pci.ko` and link rt2x00 MMIO/PCI helpers.
- Probe signals include successful EEPROM read, valid RF2420/RF2421 detection, GPIO rfkill setup, and no BBP access failures.
- Runtime smoke tests should cover scan, association, TX/RX traffic, beaconing, rfkill polling, suspend/resume, and interrupt recovery.
