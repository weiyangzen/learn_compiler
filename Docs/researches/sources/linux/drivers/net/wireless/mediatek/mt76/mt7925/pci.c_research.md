# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/pci.c

## Purpose
This file is the PCIe bus driver for MT7925E devices. It binds PCI IDs, maps MMIO, installs MT7925-specific register translation, configures interrupts and DMA queues, registers the wireless device, and implements PCI suspend/resume/remove/shutdown.

## Important APIs/Data Structures
Key APIs are `mt7925_pci_probe()`, `mt7925_pci_remove()`, `mt7925_pci_suspend()`, `_mt7925_pci_resume()`, and `mt7925_dma_init()`. The file defines `mt7925_pci_device_table`, a `mt76_driver_ops` instance, a PCIe `mt792x_hif_ops`, and an `mt792x_irq_map`. Register access is wrapped through `mt7925_rr()`, `mt7925_wr()`, and `mt7925_rmw()` using `__mt7925_reg_addr()`.

## Control Flow
Probe enables the PCI device, maps BAR0, allocates IRQ vectors, sets DMA mask, optionally disables ASPM, clones mac80211 ops based on firmware capabilities, allocates `mt76_dev`, installs remapped bus ops, takes driver ownership, resets WFSYS, requests IRQ, initializes DMA, then registers the MT7925 device. Suspend aborts ROC, moves to driver ownership, updates regulatory wait state, enables deep sleep, asks firmware to suspend HIF, disables NAPI/DMA/interrupts, and gives ownership to firmware. Resume reverses this: driver ownership, conditional WPDMA reinit, interrupt/DMA/NAPI enable, HIF resume, deep-sleep restore, and deferred regulatory update.

## Dependencies
It depends on Linux PCI and PM APIs, mt76 MMIO/DMA helpers, shared MT792x PM/DMA logic, MT7925 MAC/MCU/register/regulatory functions, and mac80211 device registration.

## Integration Points
The file connects the kernel PCI core to `mt7925_ops`, shared `mt792x_dma_*` functions, `mt7925e_mcu_init()`, `mt7925e_mac_reset()`, and regulatory resume handling via `mt7925_mcu_regd_update()`.

## Risks
Register remapping is fragile because L1/L2 remap state is saved/restored around indirect accesses. Suspend/resume has multiple timeout paths where NAPI, DMA, and HIF state must be restored consistently. ASPM, firmware ownership, and WPDMA reinit ordering are hardware-sensitive.

## Test/Build Signals
Build requires PCI support and successful resolution of MT7925/MT792x symbols. Runtime signals include successful `module_pci_driver()` binding, ASIC revision logging, firmware registration, working suspend/resume, no DMA timeout, and RX/TX interrupts firing after resume.
