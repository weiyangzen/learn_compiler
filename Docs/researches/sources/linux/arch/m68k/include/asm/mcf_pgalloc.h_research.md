# Research: sources/linux/arch/m68k/include/asm/mcf_pgalloc.h

## Purpose
Implements ColdFire-specific page-table allocation and freeing helpers used by the m68k MMU subsystem.

## Important APIs/Data Structures
- Defines `pte_free_kernel()`, `pte_alloc_one_kernel()`, `pmd_alloc_kernel()`, `pmd_populate()`, `__pte_free_tlb()`, `pte_alloc_one()`, `pte_free()`, `pgd_free()`, and `pgd_alloc()`.
- Exports `bad_pmd_string[]` and documents that PMDs are embedded in PGDs on this implementation.

## Control Flow
- Allocation helpers request page-table descriptors with DMA-capable GFP flags, run page-table constructors, and return mapped addresses.
- Free paths convert virtual pointers back to `ptdesc` objects, run destructors, and release them.
- `pgd_alloc()` clones `swapper_pg_dir` and clears the user portion below `PAGE_OFFSET`.

## Dependencies
- Includes `asm/tlb.h` and `asm/tlbflush.h`.
- Depends on generic page-table descriptor helpers such as `pagetable_alloc()`, `virt_to_ptdesc()`, `pagetable_pte_ctor()`, and `swapper_pg_dir`.

## Integration Points
- Used by the m68k MM code for process address-space creation, teardown, and TLB-gather freeing on ColdFire MMU systems.

## Risks
- The implementation relies on the architectural assumption that each PGD entry contains a permanent PMD; violating that model would break `pmd_free()` and `pmd_alloc_kernel()`.
- GFP flag choices and DMA requirements are architecture-specific and can affect memory pressure or allocation locality.

## Test/Build Signals
- Build signal is successful MM subsystem compilation for ColdFire MMU configs.
- Runtime validation includes fork/exec/mmap stress, page-table teardown, and TLB-gather freeing without memory leaks or corruption.
