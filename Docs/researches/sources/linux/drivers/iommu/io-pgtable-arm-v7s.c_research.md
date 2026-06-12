# Research: sources/linux/drivers/iommu/io-pgtable-arm-v7s.c

## Purpose
Implements the ARMv7 short-descriptor io-pgtable backend, including mapping, unmapping, IOVA translation, MediaTek physical-address extensions, and optional built-in selftests.

## Important APIs/Data Structures
Exports backend initializer `io_pgtable_arm_v7s_init_fns`. Main data structure is `struct arm_v7s_io_pgtable` with `pgd` and L2 table cache. Core functions are `arm_v7s_alloc_pgtable()`, `arm_v7s_map_pages()`, `arm_v7s_unmap_pages()`, `arm_v7s_iova_to_phys()`, and `arm_v7s_free_pgtable()`.

## Control Flow
Allocation validates IAS/OAS and quirks, creates an L2 slab cache, restricts supported page sizes, fills PRRR/NMRR/TCR/TTBR config, and allocates the level-1 table. Map walks from level 1, allocating level-2 tables as needed, installing table entries atomically, or writing leaf/contiguous entries. Unmap clears leaf entries, frees child tables when a table entry is removed, and adds TLB gather pages. Translation walks table entries until it finds a valid leaf and reconstructs the physical address.

## Dependencies
Depends on generic io-pgtable types, DMA mapping for non-coherent walks, kmem caches, `kmemleak`, IOMMU TLB gather helpers, and ARM/MediaTek quirk bits.

## Integration Points
Registered in `io-pgtable.c` for `ARM_V7S`. Used by ARM 32-bit IOMMU drivers that need short-descriptor page tables. Optional `CONFIG_IOMMU_IO_PGTABLE_ARMV7S_SELFTEST` runs built-in sanity tests at `subsys_initcall`.

## Risks
Partial unmap of contiguous large entries is rejected. MediaTek extensions alter PTE physical address encoding and table allocation constraints. This subset contains an apparent stray `}` after `__arm_v7s_unmap()`, which is a build risk. Non-coherent table sync must match hardware walker expectations.

## Test/Build Signals
Build gated by `CONFIG_IOMMU_IO_PGTABLE_ARMV7S`. Selftest signal is `self test ok`; functional signals are map/unmap/iova_to_phys behavior and correct TLB gather callbacks.
