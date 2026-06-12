# Research: sources/linux/drivers/iommu/omap-iopgtable.h

## Purpose
`omap-iopgtable.h` defines the OMAP IOMMU page-table format. It describes L1 page-directory and L2 page-table sizes, descriptor type bits, index helpers, and the translation helper used to convert mapped IOVA addresses back to physical addresses.

## Important APIs/Data Structures
- `IOPGD_*` constants define the L1 page-directory indexing shift, entry coverage, masks, and total table size.
- `IOSECTION_*` and `IOSUPER_*` constants describe 1 MiB section and 16 MiB supersection mappings at L1.
- `IOPTE_*` and `IOLARGE_*` constants describe 4 KiB small pages and 64 KiB large pages at L2.
- `PTRS_PER_IOPGD`, `IOPGD_TABLE_SIZE`, `PTRS_PER_IOPTE`, and `IOPTE_TABLE_SIZE` size OMAP page tables for allocation and DMA sync.
- Descriptor type macros include `IOPGD_TABLE`, `IOPGD_SECTION`, `IOPGD_SUPER`, `IOPTE_SMALL`, and `IOPTE_LARGE`, plus `iopgd_is_*()` and `iopte_is_*()` predicates.
- Address helpers include `iopgd_index()`, `iopgd_offset()`, `iopgd_page_paddr()`, `iopgd_page_vaddr()`, `iopte_index()`, and `iopte_offset()`.
- `omap_iommu_translate()` combines descriptor base bits with the page offset from the IOVA.

## Control Flow
The main driver uses this header in map, unmap, and translation flows. A map first chooses whether a page size is represented as an L1 supersection/section or an L2 large/small page. L2 mappings allocate an L2 table, store an `IOPGD_TABLE` descriptor in L1, then index the L2 table using `iopte_index()`. Unmap reverses the process by checking whether an L1 descriptor is a table, section, or supersection, clearing the appropriate number of entries, and potentially freeing now-empty L2 tables. `iova_to_phys` reads descriptors and calls `omap_iommu_translate()` with the matching mask.

## Dependencies
The header only includes `linux/bitops.h`, but it depends conceptually on 32-bit OMAP IOVA layout and on `phys_to_virt()` being valid for page-table physical addresses when `iopgd_page_vaddr()` is used by the driver.

## Integration Points
`omap-iommu.c` is the primary consumer. The definitions must match OMAP hardware table-walker expectations and the page-size bitmap advertised by the domain ops. DMA sync sizes and alignments in the driver are derived from these constants.

## Risks
The table helpers assume page-table DMA addresses are also CPU-physical addresses that `phys_to_virt()` can translate. Descriptor predicates are compact bit tests; a mismatched type bit can produce incorrect free, translate, or remap behavior. Supersection and large-page mappings use repeated entries, so unmap must rewind to the first entry or it can leak partial descriptors.

## Test/Build Signals
Build signals are compile-time users in `omap-iommu.c`. Functional signals are correct map/unmap and `iova_to_phys` behavior for all four supported sizes: 4 KiB, 64 KiB, 1 MiB, and 16 MiB. Fault-free hardware table walking after DMA sync confirms the descriptor layout matches hardware.
