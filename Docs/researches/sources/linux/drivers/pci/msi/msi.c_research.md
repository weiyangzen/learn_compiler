# Research: sources/linux/drivers/pci/msi/msi.c

## Purpose

This file implements the common PCI MSI and MSI-X enable, restore, mask, message write, shutdown, and free logic. It validates device and bus support, creates MSI descriptors, asks irqdomain or legacy code to allocate IRQs, programs MSI/MSI-X hardware, and restores interrupt state after power transitions.

## Important APIs/Data Structures

- `pci_msi_enable` is the global MSI enable switch controlled by `pci_no_msi()`.
- `__pci_enable_msi_range()` and `__pci_enable_msix_range()` are the internal vector allocation entry points for MSI and MSI-X.
- `pci_msi_vec_count()` reports a device's multi-MSI vector capacity.
- `pci_msi_update_mask()`, `pci_msi_mask_irq()`, and `pci_msi_unmask_irq()` update mask state used by IRQ chip callbacks.
- `__pci_read_msi_msg()`, `__pci_write_msi_msg()`, and `pci_write_msi_msg()` read or write MSI messages in config space or MSI-X tables.
- `pci_msi_shutdown()`, `pci_msix_shutdown()`, `pci_free_msi_irqs()`, `__pci_restore_msi_state()`, and `__pci_restore_msix_state()` handle teardown and resume.

## Control Flow

MSI enable starts with `pci_msi_supported()`, state checks, vector count discovery, managed-resource setup, and device-domain setup. `msi_capability_init()` disables MSI during setup, creates an MSI descriptor, masks all vectors, allocates IRQs through `pci_msi_setup_msi_irqs()`, verifies address masks, disables INTx, enables MSI, frees the old pin IRQ, and points `dev->irq` at the MSI vector. Retry loops accept positive "try fewer vectors" returns.

MSI-X enable validates entries and hardware table size, optionally supports virtual vectors, creates MSI-X descriptors, maps the MSI-X table, enables MSI-X with mask-all set, allocates IRQs, masks stale table entries when needed, disables INTx, clears mask-all, and frees the old pin IRQ. Shutdown paths reverse hardware enablement, restore INTx, remap pin IRQs, and leave MSI unmasked or MSI-X masked according to expected initial states.

Message writes avoid touching disconnected or non-D0 devices. MSI-X message updates temporarily mask an unmasked entry because changing address/data while unmasked is undefined.

## Dependencies

The file depends on generic MSI descriptors, IRQ affinity helpers, irqdomain support, PCI config-space and resource accessors, architecture hooks such as `arch_restore_msi_irqs()`, pcibios IRQ allocation, and internal helpers from `msi.h`.

## Integration Points

Public PCI IRQ vector APIs call into these internal enable/free paths. `irqdomain.c` supplies allocation and per-device domain support. `pcidev_msi.c` supplies capability offsets and the MSI address mask discovered during enumeration. Power-management code calls the restore and shutdown routines through PCI core paths.

## Risks

Enablement has many state gates: MSI and MSI-X are mutually exclusive, devices must be in D0, bus ancestors may forbid MSI, and the MSI domain may not support requested features. MSI-X table mapping and mask state require strict ordering to avoid stale interrupts. Managed-resource MSI cleanup depends on devres ordering relative to MSI core device data. Error unwinds must unmask or free descriptors consistently across irqdomain and legacy allocation paths.

## Test/Build Signals

- Build signal: exported symbols such as `pci_msi_vec_count()`, `pci_write_msi_msg()`, and mask callbacks resolve for PCI MSI users.
- Runtime signal: `pci_alloc_irq_vectors()` requests succeed for valid MSI and MSI-X devices and return reduced vector counts when appropriate.
- Resume signal: MSI/MSI-X messages and mask state survive suspend/resume through restore helpers.
- Failure signal: invalid state combinations return `-EINVAL`, unsupported domains return `-ENOTSUPP` or `-ENODEV`, and insufficient vectors return `-ENOSPC`.
