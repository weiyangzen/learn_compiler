# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/pci.c

## Purpose

`pci.c` is the PCI probe/remove layer for MT7996-family devices. It handles primary WLAN PCI functions and secondary HIF PCI functions, wires MMIO probe results to IRQ/WED setup, initializes optional NPU support, and starts device registration.

It supports MT7996, MT7992, and MT7990 primary IDs plus matching `_2` secondary HIF IDs.

## Important APIs/Data Structures

- PCI ID tables:
  - `mt7996_pci_device_table` lists primary device IDs.
  - `mt7996_hif_device_table` lists secondary HIF device IDs.
- Global secondary-HIF tracking:
  - `hif_list`, `hif_lock`, and `hif_idx`.
  - `struct mt7996_hif` instances are allocated for secondary HIF functions and stored in the list.
- Probe helpers:
  - `mt7996_pci_hif2_probe()` records a secondary HIF device's MMIO BAR, IRQ, and PCIe link information.
  - `mt7996_pci_init_hif2()` writes a recognition ID into the primary device and looks up the matching secondary HIF.
  - `mt7996_pci_get_hif2()` scans the HIF list for matching `MT_PCIE_RECOG_ID`.
- Driver objects:
  - `mt7996_hif_driver` handles secondary HIF IDs.
  - `mt7996_pci_driver` handles primary device IDs.

## Control Flow

`mt7996_pci_probe()` is shared by both primary and secondary PCI drivers. It enables the PCI device, maps BAR0, sets bus mastering, configures DMA masks, and disables ASPM. If the probed ID is a secondary HIF ID, control goes to `mt7996_pci_hif2_probe()`, which stores the HIF object and returns.

For primary IDs, probe calls `mt7996_mmio_probe()` to allocate and initialize the mt76/MT7996 device. It resets WFSYS, tries to discover a matching HIF2, stores it in `dev->hif2`, initializes NPU metadata with `mt76_npu_init()`, and initializes WED or fallback IRQ vectors for the primary HIF.

After requesting the primary IRQ, probe masks interrupts and enables the PCIe MAC interrupt master switch. If `dev->hif2` exists, it initializes WED or IRQ vectors for the secondary HIF, requests a second shared IRQ, masks HIF2 interrupts, and enables the second PCIe MAC interrupt master switch. Finally, it calls `mt7996_register_device()`.

Error paths unwind in reverse order: free HIF2 IRQ/WED/vector, release HIF2 reference, free primary IRQ/WED/vector, and free the mt76 device.

Remove paths are split. `mt7996_hif_remove()` removes the secondary HIF from the global list. `mt7996_pci_remove()` releases the HIF2 reference and unregisters the primary device.

## Dependencies

- Includes Linux kernel, module, and PCI headers.
- Includes local `mt7996.h`, `mac.h`, and shared `../trace.h`.
- Depends on MMIO APIs from `mmio.c`: `mt7996_mmio_probe()`, `mt7996_mmio_wed_init()`, and `mt7996_irq_handler()`.
- Depends on device lifecycle functions declared in `mt7996.h`: `mt7996_wfsys_reset()`, `mt7996_register_device()`, and `mt7996_unregister_device()`.
- Uses mt76 helpers for PCI ASPM disabling, device freeing, MMIO writes, and optional NPU initialization.
- Uses WED helpers for detach decisions in error cleanup.

## Integration Points

- `mmio.c` registers `mt7996_hif_driver` before `mt7996_pci_driver`, allowing secondary HIF devices to be available when a primary device probes.
- `mt7996_mmio_probe()` returns the core `mt7996_dev`; `pci.c` then attaches PCI IRQ and optional WED state around it.
- `dev->hif2` is consumed by MMIO, DMA, WED, MCU, and NPU code to choose dual-HIF register/queue paths.
- PCI IDs and firmware module metadata in this file connect Linux device matching to the firmware names declared in `mt7996.h`.

## Risks

- Secondary HIF pairing depends on the recognition ID written by the primary and read by the secondary list entry. Probe ordering or stale list entries could prevent HIF2 attachment.
- `pci_get_device()` calls in `mt7996_pci_init_hif2()` are used only as existence checks and do not retain returned devices, so reference behavior should be reviewed if changed.
- Error unwinding has many WED/non-WED and HIF2/non-HIF2 branches; cleanup mismatches can leak IRQ vectors, WED attachments, or device references.
- Primary and secondary IRQs are requested with the same device instance pointer, so interrupt handling must reliably distinguish source through registers/WED status.
- DMA mask assumptions are fixed at 36-bit streaming and 32-bit coherent; platform incompatibility fails probe.

## Test/Build Signals

- Build should expose both `mt7996_pci_driver` and `mt7996_hif_driver` symbols used by `mmio.c`.
- Probe tests should cover primary-only and dual-HIF hardware, WED enabled and disabled, and all primary/secondary chip IDs.
- Runtime signals include successful BAR mapping, DMA mask setup, IRQ request, HIF2 recognition, WED attach/fallback, and `mt7996_register_device()` success.
- Remove/unload tests should verify secondary HIF list removal, HIF2 reference release, device unregister, and no IRQ/vector/WED leaks.
