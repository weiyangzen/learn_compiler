# Research: sources/linux/drivers/pci/msi/msi.h

## Purpose

This header is the internal contract for PCI MSI/MSI-X support. It declares shared setup, teardown, masking, enable, restore, and irqdomain helpers used by the PCI MSI implementation files.

## Important APIs/Data Structures

- `msix_table_size()` computes the MSI-X table size from capability flags.
- `pci_msi_mask()`, `pci_msi_unmask()`, `pci_msix_mask()`, and `pci_msix_unmask()` are inline helpers around config-space or MSI-X table mask state.
- `pci_msix_desc_addr()` computes the MMIO address of a descriptor's MSI-X table entry.
- `__pci_msi_mask_desc()` and `__pci_msi_unmask_desc()` dispatch to MSI or MSI-X masking based on descriptor attributes.
- `msi_multi_mask()` computes the mask covering all vectors in a multi-MSI descriptor.
- `enum support_mode` controls whether `pci_msi_domain_supports()` treats legacy fallback as feature support.

## Control Flow

Callers use the inline helpers to update descriptor cached mask state and hardware mask bits. MSI-X writes target the table entry vector-control register and flush mask writes with a read when required. The header also selects real legacy fallback declarations or warning stubs depending on `CONFIG_PCI_MSI_ARCH_FALLBACKS`.

## Dependencies

The header depends on `linux/pci.h`, `linux/msi.h`, PCI register definitions, `struct msi_desc`, and `struct pci_dev`. Its declarations are implemented by `msi.c`, `irqdomain.c`, and `legacy.c`.

## Integration Points

All PCI MSI implementation files include this header. It is the local boundary between generic PCI MSI logic, irqdomain logic, and legacy architecture fallback logic.

## Risks

The MSI-X vector-control helper explicitly does not flush every write and does not update cached control state. Callers must know when a flush or cache update is required. `msi_multi_mask()` must avoid undefined shifts for large multi-message capability values, which is why it special-cases values at or above five.

## Test/Build Signals

- Build signal: all PCI MSI implementation units compile against this shared internal API.
- Runtime signal: mask/unmask changes are reflected in MSI config space or MSI-X table entries.
- Configuration signal: builds without legacy fallbacks use warning stubs and should route through irqdomain support.
