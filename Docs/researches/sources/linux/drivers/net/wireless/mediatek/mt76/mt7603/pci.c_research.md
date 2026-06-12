# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/pci.c

## Purpose
This file is the PCI bus glue for MT7603 wireless devices. It matches MediaTek PCI device ID `0x7603`, enables and maps the PCI device, allocates the mt76-backed mt7603 device object, installs the interrupt handler, and delegates common device initialization to the mt7603 core.

## Important APIs/Data Structures
`mt76pci_device_table` is the module-visible PCI ID table. `mt76pci_probe()` is the main attach routine and `mt76pci_remove()` is the detach routine. `struct pci_driver mt7603_pci_driver` publishes the driver name, ID table, probe, and remove callbacks.

The probe path uses PCI-managed helpers such as `pcim_enable_device()`, `pcim_iomap_regions()`, `pcim_iomap_table()`, and `pci_set_master()`. It allocates the device with `mt76_alloc_device()`, initializes MMIO with `mt76_mmio_init()`, reads `MT_HW_CHIPID` and `MT_HW_REV`, masks interrupts through `MT_INT_MASK_CSR`, requests a shared IRQ, and calls `mt7603_register_device()`.

## Control Flow
Probe first enables the PCI function and maps BAR 0. It enables bus mastering and restricts DMA to a 32-bit mask. After mt76 device allocation, it derives `struct mt7603_dev` with `container_of`, binds MMIO, reads and logs the ASIC revision, disables all interrupts, and registers `mt7603_irq_handler` on `pdev->irq`.

If IRQ request and common registration succeed, probe returns zero. Any failure after allocation jumps to `error`, frees the mt76 device, and returns the failing code. Remove obtains the `mt76_dev` from PCI driver data and passes the containing mt7603 device to `mt7603_unregister_device()`.

## Dependencies
The file depends on Linux PCI, kernel, and module APIs plus `mt7603.h`. Hardware register names come from `regs.h` through that header. It depends on the shared mt76 allocation/MMIO helpers and on common mt7603 registration, unregistration, and IRQ code implemented outside this file.

## Integration Points
This is the PCI entry point that hands a mapped device to the common mt7603 core. `MODULE_DEVICE_TABLE(pci, ...)` exposes autoload metadata. `MODULE_FIRMWARE()` declares the MT7603 E1/E2 firmware files so userspace firmware loaders know the runtime dependency.

## Risks
The driver assumes BAR 0 is the correct MMIO BAR and that 32-bit DMA is sufficient. Failure after `mt7603_register_device()` is not handled locally because success transfers lifecycle responsibility to remove/unregister paths. Interrupts are masked before request, which is important; enabling them too early elsewhere could race with partially initialized state.

## Test/Build Signals
Build signals include successful compilation with PCI enabled and module alias generation for the MediaTek device ID. Runtime signals include `ASIC revision` logging during probe, successful IRQ request, successful firmware load through later core initialization, and clean remove without IRQ or DMA teardown warnings.
