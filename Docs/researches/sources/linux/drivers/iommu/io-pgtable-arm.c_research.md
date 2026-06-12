# Research: sources/linux/drivers/iommu/io-pgtable-arm.c

## Purpose
Implements CPU-agnostic ARM LPAE io-pgtable backends for ARM 32/64-bit stage-1, stage-2, and Mali LPAE page-table formats, including dirty tracking and page-table walks.

## Important APIs/Data Structures
Exports `io_pgtable_arm_64_lpae_s1_init_fns`, `io_pgtable_arm_64_lpae_s2_init_fns`, `io_pgtable_arm_32_lpae_s1_init_fns`, `io_pgtable_arm_32_lpae_s2_init_fns`, and `io_pgtable_arm_mali_lpae_init_fns`. Core structure is `struct arm_lpae_io_pgtable`; main ops are `arm_lpae_map_pages()`, `arm_lpae_unmap_pages()`, `arm_lpae_iova_to_phys()`, `arm_lpae_read_and_clear_dirty()`, and `arm_lpae_pgtable_walk()`.

## Control Flow
Allocation restricts page sizes, computes levels/start level/PGD bits, fills format-specific register config, allocates a PGD, and publishes TTBR/VTTBR/transtab. Mapping validates IOVA/PA/prot, recursively allocates tables, atomically installs table pointers, and writes leaf PTEs with proper memory barriers. Unmap recursively clears matching entries, frees child tables, and records TLB invalidations. Walk helpers traverse leaf and table entries for translation, explicit page-table walk, or dirty-bit collection/clearing.

## Dependencies
Depends on generic io-pgtable APIs, DMA mapping for non-coherent walks, `iommu-pages.h`, ARM LPAE register constants from `io-pgtable-arm.h`, kernel atomics/barriers, and IOMMU dirty bitmap helpers.

## Integration Points
Registered through `io-pgtable.c` for LPAE formats and consumed by ARM SMMU, KVM/stage-2, and Mali users. Supports custom allocators via init-fn capabilities.

## Risks
Page-table synchronization is delicate for non-coherent walkers and concurrent table installation. Granule/address-size combinations and concatenated PGDs must match architecture rules. Dirty tracking is only valid for `ARM_64_LPAE_S1`. This subset shows apparent source damage: duplicated comment opener, duplicated `tcr->irgn` assignment, and a stray `}` after `arm_lpae_free_pgtable()`, all of which are build/test risks in this checkout.

## Test/Build Signals
KUnit coverage is in `io-pgtable-arm-selftests.c`. Runtime signals include successful allocation for valid IAS/OAS/granule combinations, map/unmap translation correctness, TLB gather calls, and dirty bitmap updates.
