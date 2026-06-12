# Research: sources/linux/arch/powerpc/platforms/powernv/pci-ioda.c

## Purpose
`pci-ioda.c` is the main PowerNV IODA PHB implementation. It manages PE allocation and configuration, EEH freeze/unfreeze logic, MMIO segment ownership, DMA/IOMMU window setup, MSI domains, debugfs diagnostics, and PHB initialization for IODA2/IODA3/OpenCAPI hardware.

## Important APIs/Data Structures
- `struct pnv_phb` and `struct pnv_ioda_pe` from `pci.h` are the core state objects.
- PE lifecycle helpers: `pnv_ioda_alloc_pe()`, `pnv_ioda_free_pe()`, `pnv_ioda_configure_pe()`, `pnv_ioda_deconfigure_pe()`, `pnv_ioda_setup_dev_PE()`, `pnv_ioda_setup_bus_PE()`.
- EEH helpers: `pnv_ioda_freeze_pe()`, `pnv_ioda_unfreeze_pe()`, `pnv_ioda_get_pe_state()`, and PELTV setup helpers.
- DMA/IOMMU helpers: `pnv_pci_ioda2_setup_dma_pe()`, bypass-window setup, TCE invalidation, ownership transfer for VFIO-like use cases.
- MSI plumbing: `pnv_msi_irq_chip`, `pnv_irq_domain_ops`, `pnv_pci_init_ioda_msis()`.
- PHB init: `pnv_pci_init_ioda_phb()`, plus wrappers for IODA2 and NPU/OpenCAPI variants.

## Control Flow
- Early parameters can disable IOMMU bypass (`iommu=nobypass`) or force PHB reset.
- PHB init parses DT resources, OPAL IDs, PE counts, MMIO windows, diagnostic buffer sizing, and MSI ranges; allocates PE/segment bookkeeping; reserves special PEs; resets IODA tables; optionally resets the PHB; and registers PCI controller ops.
- During device/bus configuration, the code assigns PEs either per bus or per device, taking M64 segment ownership into account and programming PE mappings into firmware.
- DMA setup creates a default 32-bit TCE table, optionally enables a 64-bit real-mode bypass window, registers the IOMMU group, and later services device attachment through `dma_dev_setup`.
- MSI setup allocates vectors from a bitmap, builds a Linux MSI irq domain on top of the platform parent domain, and uses OPAL to compose per-device MSI messages.
- Device removal tears down DMA windows, MMIO segment assignments, PELTV state, and PE allocations, including compound PE slave cleanup.

## Dependencies
- Linux PCI, MSI, IOMMU, EEH, irq domain, debugfs, OF resource parsing.
- OPAL PCI/EEH/MSI/TCE firmware APIs.
- Helper library units `pci.c`, `pci-ioda-tce.c`, and `pci-sriov.c`.

## Integration Points
- `pnv_pci_init()` in `pci.c` discovers matching PHBs and calls into this file.
- Provides the `pci_controller_ops` implementation used for DMA setup, device enable checks, bridge resource alignment, release, shutdown, and IOMMU grouping.
- Exposes PE and DMA helpers used by SR-IOV code and other PowerNV PCI logic.

## Risks
- This is the most complex PowerNV PCI file; PE ownership, segment mapping, and DMA window programming are tightly coupled and firmware-sensitive.
- Several behaviors depend on PHB model differences, especially MSI EOI and 64-bit DMA bypass behavior.
- Recovery and hotplug paths reuse persistent PE state; reference-counting mistakes can leave PE maps inconsistent.
- Debugfs diagnostic endpoints and PHB reset flows are powerful and easy to misuse in production debugging.

## Test/Build Signals
- No single initcall in this file; it is reached from `pnv_pci_init()` for each PHB DT node.
- Strong runtime signals include successful PHB initialization logs, MSI bitmap allocation, working DMA setup, and correct EEH behavior.
