# Research: sources/linux/arch/powerpc/mm/book3s64/hash_tlb.c

## Purpose
Implements TLB and HPTE flush batching for hash MMU systems. It turns Linux PTE or PMD invalidations into immediate or deferred hash-table invalidations while preserving the metadata needed to remove the right HPTEs later.

## Important APIs/Data Structures
- `hpte_need_flush()`: main enqueue-or-flush helper when a Linux PTE changes.
- `__flush_tlb_pending()` and `hash__tlb_flush()`: drain the current CPU's pending batch.
- `__flush_hash_table_range()` and `flush_hash_table_pmd_range()`: special-purpose range flushers that preserve the Linux page tables.
- `DEFINE_PER_CPU(struct ppc64_tlb_batch, ppc64_tlb_batch)`: per-CPU batch state exported for KUnit visibility.

## Control Flow
When a mapping changes, callers provide the `mm`, effective address, Linux PTE pointer, raw PTE value, and hugepage hint. `hpte_need_flush()` computes the effective page size and segment size, reconstructs `real_pte_t` slot metadata, and either flushes immediately or appends the entry to the per-CPU batch if lazy MMU mode is active. `__flush_tlb_pending()` decides whether to call `flush_hash_page()` once or hand the whole batch to `flush_hash_range()`. The two range helpers temporarily enable lazy MMU mode outside normal page-table teardown so they can reuse the same batching logic while walking init-mm PTEs or a PMD's subentries.

## Dependencies
- Uses `flush_hash_page()` and `flush_hash_range()` from `hash_utils.c`.
- Depends on page-size policy and `real_pte_t` encoding conventions shared with `hash_64k.c` and `hash_hugepage.c`.
- Serves generic TLB gather code through `hash__tlb_flush()`.

## Integration Points
- THP collapse handling in `hash_pgtable.c` calls `flush_hash_table_pmd_range()`.
- The native backend in `hash_native.c` reads the same `ppc64_tlb_batch` structure to perform batched invalidation.
- KUnit can reference the per-CPU batch and `__flush_tlb_pending()` because both are exported conditionally.

## Risks
- Mixing address spaces or page sizes within one pending batch is explicitly handled; failure to flush at the boundary would invalidate wrong HPTEs.
- The special range helpers intentionally violate the normal "only batch under PTE lock" rule, so their correctness depends on not modifying the Linux PTEs while batching.
- Slot reconstruction uses stored hash metadata rather than hardware table search, so stale or corrupted `real_pte_t` state would make flushes miss.

## Test/Build Signals
- `EXPORT_SYMBOL_IF_KUNIT()` marks two direct unit-test seams.
- Runtime correctness is observable through absence of stale translations after page-table teardown or THP collapse.
- The file has no standalone init path; it is exercised indirectly by page-table invalidation and TLB gather flows.
