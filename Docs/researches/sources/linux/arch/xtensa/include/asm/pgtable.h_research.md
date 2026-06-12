# Research: sources/linux/arch/xtensa/include/asm/pgtable.h

## Purpose
- Defines the Xtensa Linux page-table contract: two-level folding, virtual layout constants, and the bit-level PTE encoding used by the MMU and fault handlers.
- Bridges generic Linux VM concepts onto Xtensa-specific cache attributes, privilege rings, executable semantics, and swap-entry reuse of low PTE bits.

## Important APIs/Data Structures
- Layout and sizing macros such as `PGDIR_SHIFT`, `PTRS_PER_PTE`, `PTRS_PER_PGD`, `VMALLOC_START`, `TLBTEMP_BASE_1`, and `TLBTEMP_SIZE`.
- Protection and flag constants such as `_PAGE_*`, `PAGE_*`, `_PAGE_CHG_MASK`, `_PAGE_DIRECTORY`, and swap-specific `_PAGE_SWP_EXCLUSIVE`.
- Exports `swapper_pg_dir` and `paging_init()` when `CONFIG_MMU` is enabled.

## Control Flow
- Compile-time configuration selects different user/kernel ring values, MMU versus noMMU address layout, and old-hardware versus newer-hardware `_PAGE_NONE` and `_PAGE_HW_VALID` encodings.
- Downstream fault and TLB code use these macros to classify present versus invalid entries, derive writable or executable state, and build kernel or user mappings.

## Dependencies
- Depends on `asm/page.h`, `asm/kmem_layout.h`, and `asm-generic/pgtable-nopmd.h` for page-size, address-space, and folded-PMD support.
- Its cache-aliasing and temporary-TLB constants assume cache geometry macros such as `DCACHE_WAY_SIZE` and `ICACHE_WAY_SIZE` are already defined by the Xtensa core headers.

## Integration Points
- Consumed by the Xtensa page-fault, TLB-miss, and store-prohibited handlers in `entry.S`, plus generic MM helpers that create or inspect PTEs.
- Shapes the semantics used by `uaccess`, TLB flushing, and cache alias workarounds elsewhere in the arch tree.

## Risks
- This file is the architectural truth for page attributes; one incorrect bit assignment can make faults unrecoverable or silently weaken permissions.
- The comments document hardware-version-dependent layouts, so changes must preserve compatibility with older cores that treat execute or valid bits differently.

## Test/Build Signals
- Build signal is successful compilation of generic MM code against Xtensa page-table helpers and the absence of missing macro references.
- Runtime signals are correct TLB refill behavior, writable-fault promotion in the fast store-prohibited path, and stable vmalloc/cache-alias handling.
