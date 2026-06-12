# Research: sources/linux/arch/s390/include/asm/pci.h

## Purpose
Acts as the central s390 zPCI architecture header, defining device/bus state, firmware-facing identifiers, DMA/IRQ/IOMMU integration hooks, sysfs group exposure, and the main API surface for PCI function lifecycle management.

## Important APIs/data structures
Core structures are `struct zpci_fmb`, `struct zpci_bus`, `struct zpci_bar_struct`, and especially `struct zpci_dev`. Important APIs cover the full lifecycle: `zpci_create_device()`, `zpci_add_device()`, `zpci_enable_device()`, `zpci_disable_device()`, `zpci_scan_devices()`, `clp_query_pci_fn()`, `zpci_dma_init_device()`, `zpci_set_irq()`, `zpci_fmb_enable_device()`, and many more.

## Control flow
The implied control flow is firmware-driven enumeration followed by arch-managed enablement: CLP queries discover or refresh function metadata, device state transitions move between standby/configured/reserved, DMA and IRQ resources are registered, optional measurement blocks are enabled, and error/hotplug paths update or tear down state.

## Dependencies
Depends on generic PCI, IRQ domain, IOMMU, hotplug, and multiple s390-local headers (`pci_clp`, `pci_debug`, `pci_insn`, `sclp`). It also carries KVM passthrough adjacency through `struct kvm_zdev` and zPCI KVM hooks.

## Integration points
This file is the integration hub for s390 PCI support: firmware CLP commands, MMIO access through zPCI instructions, DMA translation setup, MSI/adapter interrupts, sysfs exposure, error reporting, measurement blocks, and virtualization/passthrough.

## Risks
`struct zpci_dev` aggregates many lifetimes and locks, so state transitions are delicate. Handle refresh, RID/TID validity, MIO capability, DMA limits, and IRQ setup all have to remain coherent across hotplug and error recovery. This header is high-risk because it is both broad and architecture-specific.

## Test/build signals
Signals come from full PCI enumeration and device operation on s390, including DMA, MSI, sysfs, hotplug, error recovery, and passthrough cases. Build-only validation is weak because many semantics depend on firmware responses and hardware capabilities.
