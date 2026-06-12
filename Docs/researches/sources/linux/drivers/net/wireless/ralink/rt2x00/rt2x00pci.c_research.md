# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00pci.c

## Purpose
`rt2x00pci.c` is the generic PCI bus glue for rt2x00 PCI and PCIe devices. It enables the PCI function, maps register space, allocates common EEPROM/RF backing stores, creates the mac80211 hardware object, delegates device probing to rt2x00lib, and wires suspend/resume.

## Important APIs/Data Structures
- `rt2x00pci_probe()` is the exported probe helper used by chip-specific PCI drivers.
- `rt2x00pci_remove()` tears down the rt2x00 device, register allocations, mac80211 hardware, and PCI state.
- `rt2x00pci_pm_ops` maps device PM callbacks to `rt2x00lib_suspend()` and `rt2x00lib_resume()`.
- Internal helpers `rt2x00pci_alloc_reg()` and `rt2x00pci_free_reg()` manage BAR0 mapping plus `rt2x00dev->eeprom` and `rt2x00dev->rf`.

## Control Flow
Probe enables the PCI device, requests regions, sets bus mastering, attempts MWI, enforces a 32-bit DMA mask, allocates `struct ieee80211_hw`, fills `struct rt2x00_dev`, sets PCI vs PCIe chip interface flags, maps BAR0, allocates EEPROM/RF arrays, stores the PCI device id in `chip.rt`, and calls `rt2x00lib_probe_dev()`. Each error path unwinds only the resources acquired so far. Remove performs the reverse high-level sequence: `rt2x00lib_remove_dev()`, register memory free, `ieee80211_free_hw()`, MWI clear, device disable, and region release.

## Dependencies
The file depends on Linux PCI, DMA mask, mac80211 allocation, and rt2x00 core probe/remove APIs. It includes `rt2x00.h` and `rt2x00pci.h`, and expects chip drivers to pass a fully populated `struct rt2x00_ops`.

## Integration Points
Chip-specific drivers such as `rt61pci.c` expose a small `pci_driver` whose `.probe` calls `rt2x00pci_probe(pci_dev, &chip_ops)` and whose `.remove` uses `rt2x00pci_remove`. MMIO helpers rely on the BAR mapping established here, and the queue/MMIO layers rely on the 32-bit DMA mask set during probe.

## Risks
Resource unwind ordering matters because the mac80211 hardware private area owns `struct rt2x00_dev`. Devices without 32-bit DMA support are rejected. `pci_set_mwi()` failure is logged but not fatal, so performance may differ. `rt2x00pci_remove()` disables the device before releasing regions, which differs from probe unwind order and should be kept consistent with PCI expectations if changed.

## Test/Build Signals
Build signals include chip modules resolving `rt2x00pci_probe`, `rt2x00pci_remove`, and `rt2x00pci_pm_ops`. Runtime signals include successful PCI enable/region request, valid BAR0 mapping, correct PCI/PCIe interface detection, clean probe unwind on injected allocation failures, and suspend/resume passing through rt2x00lib.
