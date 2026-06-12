# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/pci.c

## Purpose
This file implements the MT7921E PCIe driver: PCI ID matching, PCI probe/remove/shutdown, register address remapping, DMA/ring setup, interrupt setup, ASPM handling, suspend/resume, and common device registration.

## Important APIs/data structures
The module driver is `mt7921_pci_driver`. Important internal functions include `mt7921e_init_reset()`, `mt7921e_unregister_device()`, `__mt7921_reg_addr()`, `mt7921_rr()`, `mt7921_wr()`, `mt7921_rmw()`, `mt7921_dma_init()`, `mt7921_pci_probe()`, `mt7921_pci_remove()`, `mt7921_pci_suspend()`, and `mt7921_pci_resume()`. The PCI ID table maps device IDs to firmware names. `mt7921_dma_layout` handles MT7902 queue/ring differences.

## Control flow
Probe enables PCI, allocates IRQ vectors, sets DMA mask, optionally disables ASPM, allocates mt76 device/ops, maps BAR0, installs remapping bus ops, obtains firmware/driver ownership, reads chip revision, resets WFSYS, disables interrupts, requests IRQ, initializes DMA rings, and calls `mt7921_register_device()`. DMA setup attaches mt76 DMA, disables WFDMA, creates TX, MCU, firmware-download, MCU RX, optional WA RX, and data RX queues, initializes NAPI, and enables DMA. Suspend moves to driver ownership, stops ROC/PM, turns radio LED off, asks firmware for HIF suspend/deep sleep, disables NAPI/DMA/interrupts, and returns firmware ownership. Resume reverses by taking driver ownership, reinitializing WPDMA, enabling interrupts/DMA/workers/NAPI, restoring deep sleep/HIF state, regulatory data, and radio LED.

## Dependencies
The file depends on PCI, DMA, OF wakeup property support, mt76 MMIO/DMA helpers, connac2 MAC helpers, `pci_mac.c` TX/reset functions, `pci_mcu.c` MCU init/ownership functions, and common MT7921 registration.

## Integration points
`mt7921_pci_probe()` provides bus-specific `mt76_driver_ops`, `mt792x_hif_ops`, and IRQ map to the common device. The custom bus ops route high physical register accesses through `__mt7921_reg_addr()` and the L1 remap helper in `mt7921.h`. The PCI module declares required firmware blobs for MT7920, MT7921, MT7922, and MT7902.

## Risks
Register remapping must stay synchronized with hardware maps; unsupported addresses log an error and map to zero. MT7902 has special MCU queue and interrupt behavior, so regressions can be chip-specific. Suspend/resume ordering touches firmware ownership, DMA busy state, NAPI, tasklets, and interrupts; missed restoration can cause deadlocks or lost interrupts. Probe error paths must free IRQs, devices, and vectors in the right order.

## Test/build signals
Build with `CONFIG_MT7921E`. Runtime signals include PCI probe for each supported ID, ASIC revision logging, firmware load, DMA queue operation, interrupts, wakeup-source behavior, suspend/resume, ASPM option behavior, and remove/shutdown cleanup. MT7902 should be tested separately for queue layout and interrupt mask differences.
