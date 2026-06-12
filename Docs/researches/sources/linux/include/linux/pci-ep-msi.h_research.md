# Research: sources/linux/include/linux/pci-ep-msi.h

## Purpose
Declares endpoint-function side MSI doorbell allocation helpers.

## Important APIs/Data Structures
The header forward declares `struct pci_epf` and exposes `pci_epf_alloc_doorbell(struct pci_epf *epf, u16 nums)` plus `pci_epf_free_doorbell(struct pci_epf *epf)`.

## Control Flow
With `CONFIG_PCI_ENDPOINT_MSI_DOORBELL`, allocation/free are implemented by endpoint MSI doorbell support. Without it, allocation returns `-ENODATA` and free is a no-op.

## Dependencies
Uses endpoint function and integer types. It is conceptually tied to the MSI IRQ framework.

## Integration Points
PCI endpoint function drivers that need root-complex-originated doorbell MSI messages use this API alongside `struct pci_epf` doorbell fields from `pci-epf.h`.

## Risks
Callers must tolerate unavailable doorbell support. The requested count must match hardware and endpoint function expectations, or interrupt routing can fail.

## Test/Build Signals
Build coverage should include `CONFIG_PCI_ENDPOINT_MSI_DOORBELL` enabled and disabled. Runtime signals include doorbell allocation count, IRQ mapping, and successful free during EPF teardown.
