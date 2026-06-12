# Research: sources/linux/drivers/iommu/io-pgtable-dart.c

## Purpose
Implements the io-pgtable backend for Apple DART and DART2 IOMMU page-table formats, supporting coherent page-table walks, multi-TTBR top-level tables, mapping, unmapping, translation lookup, and table teardown.

## Important APIs/Data Structures
Exports `io_pgtable_apple_dart_init_fns`. Core structure is `struct dart_io_pgtable` with `levels`, `tbl_bits`, `bits_per_level`, and up to four `pgd` pointers. Main ops are `apple_dart_alloc_pgtable()`, `dart_map_pages()`, `dart_unmap_pages()`, `dart_iova_to_phys()`, and `apple_dart_free_pgtable()`.

## Control Flow
Allocation validates coherent walks, OAS/IAS, and page size, computes DART levels and top-table count, allocates each top-level table, and writes TTBR metadata into `cfg->apple_dart_cfg`. Mapping validates one fixed page size, PA range, and permissions, walks/allocates intermediate tables, then writes one or more valid leaf PTEs with subpage access covering the whole page. Unmap finds the last-level table, clears leaf entries, and queues TLB invalidations. Translation walks to the last level and combines PTE PA bits with IOVA page offset.

## Dependencies
Depends on generic io-pgtable APIs, bitfield helpers, barriers, `iommu-pages.h`, and Apple DART format constants. It assumes coherent hardware page-table walks and direct physical addressing of allocated pages.

## Integration Points
Registered by `io-pgtable.c` for `APPLE_DART` and `APPLE_DART2`. Consumed by Apple DART IOMMU drivers that use the generic io-pgtable abstraction.

## Risks
Only one page size is accepted per table via `cfg->pgsize_bitmap`, unlike multi-size backends. DART1 and DART2 encode PA and permissions differently, so format selection must be correct. Table allocation has bounded top-level table count and may return `-ENOMEM` for out-of-range top indices.

## Test/Build Signals
Build gated by `CONFIG_IOMMU_IO_PGTABLE_DART`. Runtime signals are correct `apple_dart_cfg` TTBR/level values, map/unmap return sizes, `iova_to_phys` translations, and TLB gather callbacks.
