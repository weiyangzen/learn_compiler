# Research: sources/linux/arch/um/drivers/virt-pci.c

## Purpose
- Implements UML's synthetic PCI root complex, including config-space emulation, BAR routing, MSI domain wiring, platform-device registration, and optional DT-backed enumeration.

## Important APIs/Data Structures
- Key types include declared structs `um_pci_device_reg`, `um_pci_map_iomem_data`.
- Primary callable surface includes `um_pci_cfgspace_read`, `um_pci_cfgspace_write`, `um_pci_bar_read`, `um_pci_bar_write`, `um_pci_bar_copy_from`, `um_pci_bar_copy_to`, `um_pci_bar_set`, `um_pci_rescan`, `__clear_bit`.
- Important constants/macros include `MAX_DEVICES`, `MAX_MSI_VECTORS`, `CFG_SPACE_SIZE`, `UM_PCI_MSI_FLAGS_REQUIRED`, `UM_PCI_MSI_FLAGS_SUPPORTED`.

## Control Flow
- Device registration allocates a slot in the synthetic root complex, maps config space and BAR windows into logic I/O handlers, and triggers `um_pci_rescan()` so the generic PCI core reprobes the bus.
- Guest config accesses enter through `um_pci_map_bus()` and the `struct logic_iomem_ops` callbacks, which translate reads, writes, copies, and memset-like operations into the per-device `um_pci_ops` table.
- When MSI is enabled, the file also builds a nested IRQ-domain path so synthetic PCI interrupts can be composed into UML IRQ numbers and injected through the architecture IRQ layer.

## Dependencies
- It directly includes `linux/module.h`, `linux/pci.h`, `linux/logic_iomem.h`, `linux/of_platform.h`, `linux/irqchip/irq-msi-lib.h`, `linux/irqdomain.h`, `linux/msi.h`, `linux/unaligned.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- This is the central integration point for synthetic UML PCI devices: backends such as VFIO and virtio-pcidev register `struct um_pci_device` instances here.
- It connects Linux PCI core enumeration, optional DT-backed device population, and UML's logic-I/O layer into one root-bus implementation.
- The exported registration helpers declared in `virt-pci.h` are the stable contract that other UML drivers use to appear as PCI functions.

## Risks
- The file owns several address-space translations between guest config/BAR offsets and host callbacks; off-by-one or masking mistakes would corrupt config space or BAR routing.
- Rescan timing and registration lifetime must stay aligned with PCI core expectations, especially when devices are hot-added or removed dynamically.
- MSI composition depends on synthetic domain bookkeeping and fixed IRQ-number space, so any mismatch between allocation and delivery paths can create silent interrupt routing failures.

## Test/Build Signals
- The file contains no dedicated self-test logic, so validation comes from successful UML builds and the subsystem behavior that exercises these entry points at boot or runtime.
