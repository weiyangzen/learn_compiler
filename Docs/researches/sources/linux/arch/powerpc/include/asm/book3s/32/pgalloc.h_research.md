# Research: sources/linux/arch/powerpc/include/asm/book3s/32/pgalloc.h

## Purpose
Implements page-table allocation and free helpers for 32-bit Book3S hash-MMU kernels. It adapts the generic MM layer to PPC32’s nopmd layout and fragment-based PTE allocation.

## Important APIs/Data Structures
Key APIs are `pgd_alloc/free()`, `pmd_populate_kernel()`, `pmd_populate()`, `pgtable_free()`, `pgtable_free_tlb()`, `__tlb_remove_table()`, and `__pte_free_tlb()`. The file also defines no-op `pmd_free` helpers because PPC32 Book3S does not use real PMD pages in this layout.

## Control Flow
`pgd_alloc()` allocates from the page-table cache and, on 603-class systems, copies the kernel half from `swapper_pg_dir`. Freeing routes either directly to slab or through `tlb_remove_table`, with encoded shift bits allowing deferred teardown to reconstruct whether the object was a fragment or a cache-allocated table.

## Dependencies
Depends on generic MM allocation helpers, `PGT_CACHE()`, `pte_fragment_free()`, and the architecture’s page-table index sizing. `CONFIG_PPC_BOOK3S_603` changes allocation behavior for the kernel half of the PGD.

## Integration Points
This header is used by generic mm code when building and tearing down PPC32 page tables. It connects TLB gather teardown with PowerPC-specific page-table fragment management.

## Risks
Incorrect shift encoding or fragment handling would leak or double-free page tables. The 603-specific PGD copy path is another area where stale assumptions about kernel mappings could break process address spaces.

## Test/Build Signals
Build signals are successful MM compilation under PPC32 Book3S configs. Runtime signals include stable process creation/exit, no page-table teardown corruption, and correct kernel mapping visibility in new PGDs.
