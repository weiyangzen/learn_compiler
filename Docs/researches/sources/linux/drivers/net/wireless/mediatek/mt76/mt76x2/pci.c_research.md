# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/pci.c

## Purpose
PCIe bus driver for MT76x2E devices. It matches PCI IDs, maps BARs, configures DMA, allocates the mt76 device, installs MMIO/IRQ handling, registers the wireless device, applies ASPM fixups, and handles remove/suspend/resume.

## Important APIs/Data Structures
Important objects are `mt76x2e_device_table`, `mt76x2e_probe`, `mt76x2e_remove`, suspend/resume callbacks, and the probe-local `mt76_driver_ops` pointing at shared mt76x02 TX/RX/DMA/channel hooks.

## Control Flow
Probe enables PCI, maps BAR0, sets bus mastering and 32-bit DMA, allocates `struct mt76x02_dev`, initializes MMIO, resets WLAN off, reads revision, masks interrupts, requests shared IRQ with `mt76x02_irq_handler`, then calls `mt76x2_register_device`. Resume restores PCI state, re-enables worker/NAPI, schedules polls, and calls `mt76x2_resume_device`.

## Dependencies
Depends on Linux PCI/DMA/PM APIs, mt76 MMIO core, shared mt76x02 interrupt/TX/RX helpers, and mt76x2 registration/resume/cleanup functions.

## Integration Points
Registers as `module_pci_driver`, advertises firmware/ROM patch names, and supplies mt76 driver ops consumed by the core queue and mac80211 layers.

## Risks
Probe error cleanup must free only initialized resources. Suspend/resume ordering across tasklet, worker, NAPI, PCI power, and device resume is delicate. ASPM register fixups are undocumented hardware-specific writes.

## Test/Build Signals
Build requires PCI and MAC80211 dependencies from Kconfig. Runtime signals include ASIC revision log, successful IRQ registration, firmware load through registration, and working suspend/resume on PCIe devices.
