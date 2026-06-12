# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2500pci.c

## Purpose
`rt2500pci.c` is the device-specific rt2x00 PCI/PCMCIA driver for the Ralink RT2560/RT2500 family. It manages indirect BBP/RF access, EEPROM defaults and validation, register/queue/radio initialization, channel/RF programming, TX/RX descriptor handling, interrupt/tasklet flow, mac80211 callbacks, and PCI module registration.

## Important APIs/data structures
- Register access helpers: `rt2500pci_bbp_read()`, `rt2500pci_bbp_write()`, `rt2500pci_rf_write()`, and EEPROM 93cx6 callbacks.
- Device configuration callbacks cover RX filters, interface state, ERP timing, antenna selection, channel/RF programming, txpower, retry limits, power save, link statistics, and link tuning.
- Queue/descriptor callbacks include start/kick/stop queue, entry ownership, clearing, queue base initialization, `rt2500pci_write_tx_desc()`, beacon writing, RX done fill, and TX done processing.
- Hardware lifecycle functions initialize queues, registers, BBP, IRQ masks, radio power, and device sleep/awake states.
- Probe data includes EEPROM validation/default repair, RF type detection, channel table selection for RF2522/RF2523/RF2524/RF2525/RF2525E/RF5222, and mac80211 capability setup.
- Ops/registration tables: `rt2500pci_mac80211_ops`, `rt2500pci_rt2x00_ops`, `rt2500pci_ops`, `rt2500pci_device_table`, and `rt2500pci_driver`.

## Control flow
PCI probe delegates to `rt2x00pci_probe()` with `rt2500pci_ops`. The rt2x00 core calls `probe_hw`, which reads EEPROM, fills defaults for all-ones fields, identifies RT2560 RF hardware, configures antenna/LED/rfkill/link tuning, builds band/channel information, and marks DMA/ATIM/SW sequence requirements. Radio enable programs ring base registers, timing/MAC/PCI registers, and BBP initialization. At runtime, mac80211 operations flow through rt2x00 wrappers into device-specific config callbacks. Interrupts are acknowledged through CSR7, sources are masked in CSR8, and TX status, RX done, and TBTT processing are deferred to tasklets.

## Dependencies
The file includes standard Linux kernel, PCI, EEPROM, and slab headers plus `rt2x00.h`, `rt2x00mmio.h`, `rt2x00pci.h`, and `rt2500pci.h`. It depends on the rt2x00 common core for queue abstractions, mac80211 wrappers, DMA mapping, descriptor helpers, debugfs/LED optional support, rfkill polling, and PCI power-management glue.

## Integration points
- Kconfig symbol `RT2500PCI` and the rt2x00 Makefile build this driver as `rt2500pci`.
- The PCI ID table binds vendor `0x1814`, device `0x0201`.
- The driver plugs into mac80211 via `rt2500pci_mac80211_ops` and into rt2x00 core via `rt2500pci_rt2x00_ops`.
- Channel tables map selected RF chip IDs to 2.4 GHz or 2.4/5 GHz capabilities.

## Risks
- EEPROM repair defaults can make defective cards probe, but wrong defaults may misrepresent antenna, RF, or calibration behavior.
- Indirect BBP/RF access and power-state transitions depend on polling and sleeps; failures surface as probe/radio enable errors.
- Descriptor ownership and interrupt masking are race-sensitive; TXD word 0 must be written after all other descriptor fields.
- RF5222 exposes 5 GHz channels while other RF tables do not; incorrect RF detection can expose unsupported channels.
- The code resets `rssi_offset` to the default in `probe_hw` after reading EEPROM calibration in `init_eeprom`, which is a behavior worth preserving or auditing deliberately.

## Test/build signals
- Build with `CONFIG_RT2500PCI=m` should produce `rt2500pci.ko` and link rt2x00 MMIO/PCI/EEPROM helpers.
- Probe signals include valid RT2560 detection, accepted RF chip, successful BBP readiness, and initialized channel tables.
- Runtime tests should cover scan/association on 2.4 GHz and RF5222 5 GHz hardware, TX/RX traffic, beaconing, rfkill, link tuning, suspend/resume, interrupt load, and EEPROM fallback paths.
