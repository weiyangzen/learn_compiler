# Research: sources/linux/drivers/uio/uio_pci_generic.c

## Purpose
This file provides a generic UIO driver for manually bound PCI 2.3 or PCI Express devices. It intentionally has no static device ID table, so administrators opt devices into userspace ownership through `new_id` and driver binding.

## Important APIs and Data Structures
`struct uio_pci_generic_dev` embeds `struct uio_info` and stores the `struct pci_dev`. `to_uio_pci_generic_dev()` recovers the container from UIO callbacks. `irqhandler()` uses `pci_check_and_mask_intx()` to atomically detect and mask INTx interrupts. `release()` calls `pci_clear_master()` when the UIO file closes. Probe enumerates PCI memory resources into `uio_info.mem[]`, page-aligning `addr`, `offs`, and `size`.

## Control Flow
Probe enables the device with `pcim_enable_device()`, rejects interrupt-capable devices that cannot mask INTx, allocates state, sets UIO callbacks, conditionally configures a shared IRQ, exports up to `MAX_UIO_MAPS` memory BARs, zeros unused map slots, and registers the UIO device with `devm_uio_register_device()`. The UIO core calls `irqhandler()` on interrupts and `release()` on last close.

## Dependencies
The driver depends on PCI managed enablement, PCI INTx masking support, UIO core, page alignment constants, and userspace drivers that understand the target device. It relies on dynamic PCI IDs instead of `MODULE_DEVICE_TABLE()`.

## Integration Points
Integration is through `/sys/bus/pci/drivers/uio_pci_generic/new_id`, PCI bind/unbind, `/dev/uio*`, and UIO sysfs maps. `devm_uio_register_device()` ties UIO unregistration to the PCI device lifetime.

## Risks
The file explicitly notes that using this driver with DMA-capable devices is insecure without IOMMU or device-specific containment. `pci_clear_master()` on release is a mitigation but can wedge hardware. MSI/MSI-X are not configured; interrupt support is INTx-only. Resource filtering requires exact memory flags, so unusual BAR flags may be skipped.

## Test and Build Signals
Build coverage requires PCI and UIO. Runtime validation includes dynamic ID binding, memory map creation for memory BARs, warning-only behavior for devices without IRQs, INTx interrupt masking followed by userspace re-enable, and bus mastering cleared after UIO close.
