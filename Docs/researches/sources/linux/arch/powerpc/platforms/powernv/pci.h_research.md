# Research: sources/linux/arch/powerpc/platforms/powernv/pci.h

## Purpose
`pci.h` is the private contract for the PowerNV PCI implementation. It defines PHB/PE state structures, SR-IOV bookkeeping, DMA/TCE helper prototypes, and a few key inline classification helpers.

## Important APIs/Data Structures
- `enum pnv_phb_type` and `enum pnv_phb_model`: classify PHBs for behavioral differences.
- `struct pnv_ioda_pe`: represents a Processing Element, including flags, owning device/bus, RID, IOMMU table group, DMA bypass state, MSI vector state, compound-PE links, and list membership.
- `struct pnv_phb`: host bridge-private state covering host bridge pointers, OPAL identity, debugfs, MSI allocation, EEH callbacks, IODA window sizing, segment maps, PE allocation bitmaps, reverse maps, and diagnostic buffer state.
- `struct pnv_iov_data`: PF-local SR-IOV bookkeeping for VF PE arrays, window mode, window usage, and reserved resource holes.
- Inline helpers `pnv_pci_is_m64()` and `pnv_pci_is_m64_flags()`.

## Control Flow
- This file has no runtime control flow, but its structure layout drives nearly every PE, DMA, MSI, and SR-IOV path in `pci-ioda.c`, `pci-ioda-tce.c`, `pci-sriov.c`, and `pci.c`.
- The prototypes define the internal call graph among those units.

## Dependencies
- Linux IOMMU and compiler support headers.
- PowerPC IOMMU/MSI bitmap types.

## Integration Points
- Included by all PowerNV PCI implementation files in this directory.
- Exposes selected helpers and types to the rest of the architecture code while still being a local/private header rather than a public UAPI.

## Risks
- Structure layout changes affect many translation units and can silently break assumptions about PE lifecycle or DMA setup.
- `pnv_pci_is_m64()` intentionally uses address range checks instead of resource flags because Linux resource assignment can place 64-bit BARs in the 32-bit window.

## Test/Build Signals
- Build-time signal is successful compilation/linking across the PowerNV PCI stack.
- Semantic correctness is validated indirectly by PE mapping, DMA setup, MSI routing, and SR-IOV behavior at runtime.
