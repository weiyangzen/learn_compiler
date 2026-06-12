# Research: sources/linux/arch/powerpc/platforms/powernv/pci-ioda-tce.c

## Purpose
`pci-ioda-tce.c` implements IODA TCE table allocation, multilevel table navigation, TCE set/free/exchange helpers, and table/group linking for PowerNV PCI DMA windows.

## Important APIs/Data Structures
- `pnv_pci_setup_iommu_table()`: fills core `struct iommu_table` fields for PowerNV TCE tables.
- `pnv_tce()`: central walker/allocator for direct or indirect TCE tables, with optional userspace shadow access.
- `pnv_tce_build()`, `pnv_tce_free()`, `pnv_tce_xchg()`, `pnv_tce_get()`: low-level TCE operations.
- `pnv_pci_ioda2_table_alloc_pages()` / `pnv_pci_ioda2_table_free_pages()`: allocate/free multilevel hardware and optional userspace-copy tables.
- `pnv_pci_link_table_and_group()` / `pnv_pci_unlink_table_and_group()`: attach tables to IOMMU table groups.

## Control Flow
- `pnv_ioda_parse_tce_sizes()` reads supported page sizes from DT or falls back to architecture defaults.
- Table allocation computes a suitable per-level shift from page size, window size, and requested level count, then recursively allocates table pages.
- TCE build/exchange helpers locate the relevant slot with `pnv_tce()`, allocate intermediate levels on demand if requested, and write BE TCE entries with the proper permission bits.
- Free helpers clear entries and recursively free page trees when a table is destroyed.
- Group-link helpers maintain both the table's RCU list of attached groups and the group's indexed table array.

## Dependencies
- Linux IOMMU core, PowerPC TCE/IOMMU helpers, and PowerNV PCI headers.
- RCU list management for table-group links.

## Integration Points
- Consumed heavily by `pci-ioda.c` when configuring DMA windows for PEs.
- `pci.h` exposes these helpers to the rest of the PowerNV PCI stack.

## Risks
- Multilevel table math is subtle; wrong shifts or size assumptions would corrupt DMA translation.
- `pnv_tce()` allocates intermediate levels opportunistically, so memory pressure can produce late DMA mapping failures.
- Hardware and userspace shadow tables must stay structurally consistent when both are enabled.

## Test/Build Signals
- No standalone initcall; this is a library-style compilation unit linked into the PowerNV PCI stack.
- Runtime signals come indirectly from successful DMA setup, VFIO user tables, and absence of TCE allocation/free warnings.
