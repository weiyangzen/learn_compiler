# Research: sources/linux/arch/powerpc/mm/pgtable-frag.c

## Purpose
- Manages page-table allocation through sub-page fragments so multiple PTE tables can share one physical page when the architecture allows it.
- Balances fast-path reuse from an `mm_struct`-local fragment cache against proper destructor and RCU semantics when fragments are released.

## Important APIs/Data Structures
- `pte_fragment_alloc()` is the public allocator; it first tries `get_pte_from_cache()` and falls back to `__alloc_for_ptecache()`.
- `pte_fragment_free()`, `pte_frag_destroy()`, and `pte_free_defer()` release fragments, either immediately or through RCU for user page tables.
- The code uses `ptdesc->pt_frag_refcount` plus `mm->context` fragment state to track ownership.

## Control Flow
- Allocation either pops the next fragment from `mm->context` under `page_table_lock` or allocates a new pagetable page and seeds the remaining fragments back into the cache.
- Freeing decrements the fragment refcount, handles reserved pagetable descriptors specially, and decides between immediate free and `call_rcu()` based on whether the page was marked active for deferred freeing.
- Transparent hugepage teardown marks the folio active before deferring free so the final release can happen after RCU grace.

## Dependencies
- Depends on PowerPC pagetable allocation helpers, `ptdesc` metadata, `page_table_lock`, and RCU.
- Shares `mm->context` storage with MMU context setup in `mmu_context.c`.

## Integration Points
- This allocator backs page-table creation used by generic page-table population routines in the wider PowerPC MM code.
- Its deferred-free behavior must match TLB teardown semantics so no CPU can still walk a freed fragment-backed PTE page.

## Risks
- Fragment accounting is compact and pointer-encoded; bugs in the offset math would underflow or overfree whole pagetable pages.
- The mix of kernel/user, reserved, and deferred-free cases increases the chance of lifetime bugs if callers use the wrong free path.
- When `PTE_FRAG_NR == 1`, most of the caching logic disappears, so behavior changes materially across page-table geometry choices.

## Test/Build Signals
- Compile-time behavior depends on `PTE_FRAG_NR` and `CONFIG_TRANSPARENT_HUGEPAGE`.
- There is no direct logging; successful operation is inferred from stable page-table allocation/free behavior and lack of RCU or use-after-free faults.
- Because the file hooks into low-level allocation, boot and heavy memory-management stress are the practical validation signals.
