# Research: sources/linux/arch/x86/hyperv/irqdomain.c

## Purpose
This file implements the Hyper-V root-partition IRQ domain and MSI/IOAPIC interrupt mapping layer, translating Linux IRQ allocations into Hyper-V device-interrupt hypercalls.

## Important APIs/Data Structures
- `hv_map_interrupt()` and `hv_unmap_interrupt()` issue the core Hyper-V map/unmap device interrupt hypercalls.
- `hv_build_pci_dev_id()` derives a Hyper-V PCI device identifier, including PCI-X bridge shadow-bus-range handling.
- `hv_map_msi_interrupt()` and `hv_irq_compose_msi_msg()` create or refresh Hyper-V MSI mappings.
- `hv_create_pci_msi_domain()` builds the root-partition MSI parent IRQ domain.

## Control Flow
- Mapping populates a Hyper-V interrupt descriptor with trigger mode, vector, and a VP-set target based on the chosen CPU, then sends `HVCALL_MAP_DEVICE_INTERRUPT`.
- MSI composition tears down any previous mapping, allocates new chip-private storage, maps the interrupt, and converts the returned entry into an `msi_msg`.
- Domain alloc delegates parent IRQ allocation, then installs `hv_pci_msi_controller` metadata for each IRQ.
- Teardown frees chip data and sends the corresponding unmap hypercall.

## Dependencies
- Uses Hyper-V per-CPU input/output hypercall buffers, PCI alias walking, Linux MSI library helpers, and x86 vector-domain support.

## Integration Points
- `hyperv_init()` installs `hv_create_pci_msi_domain()` for root partitions.
- Exported helpers support Hyper-V PCI MSI users and IOAPIC interrupt mapping.

## Risks
- Root partitions cannot retarget MSI mappings arbitrarily, so the code must fully unmap/remap on changes instead of using retarget hypercalls.
- Device-ID construction across DMA aliases and PCI-X bridges is nuanced; errors there misroute interrupts.
- The domain code depends on parent vector-domain behavior and assumes PCI-only devices for the MSI path.

## Test/Build Signals
- Runtime validation includes working PCI MSI/MSI-X devices in Hyper-V root partitions and correct affinity handling.
- IOAPIC map/unmap exports are additional signals for non-MSI interrupt routing.
