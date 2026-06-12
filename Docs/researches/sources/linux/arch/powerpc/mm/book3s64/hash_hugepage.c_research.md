# Research: sources/linux/arch/powerpc/mm/book3s64/hash_hugepage.c

## Purpose
Provides hash-MMU transparent hugepage fault handling for Book3S64. It converts a huge PMD mapping into one or more HPTEs and maintains the per-subpage slot array stored alongside the PMD.

## Important APIs/Data Structures
- `__hash_page_thp()`: the sole entry point, used when `hash_page_mm()` identifies a THP-backed PMD.
- `get_hpte_slot_array()`, `hpte_valid()`, `hpte_hash_index()`, and `mark_hpte_slot_valid()`: opaque helpers used to manage the deposited slot array associated with a huge PMD.
- `mmu_hash_ops.hpte_insert()` and `mmu_hash_ops.hpte_updatepp()`: backend hooks for inserting or updating huge hash entries.

## Control Flow
The function first atomically sets `H_PAGE_BUSY` and the accessed or dirty bits on the PMD, rejecting non-THP entries. It computes the subpage index based on the base page size requested by the current segment policy. If a 4K THP access collides with a previous 64K-style hash representation, it calls `flush_hash_hugepage()` and clears the slot array. When a slot for the targeted subpage is already valid, it tries `hpte_updatepp()`; otherwise it computes the primary hash group, retries through the secondary group on collision, evicts an entry if necessary, and stores the returned slot encoding. Before returning it optionally sets `H_PAGE_COMBO` for 4K-base hashing and clears the busy bit.

## Dependencies
- Called from `hash_utils.c` after the main fault walker identifies a THP PMD.
- Uses `flush_hash_hugepage()` and `htab_convert_pte_flags()` from `hash_utils.c`.
- Depends on the deposited-page-table conventions implemented in `hash_pgtable.c`.

## Integration Points
- Shares hugepage invalidation state with `hash_pgtable.c`, which deposits and withdraws the slot array storage.
- Relies on the same backend `mmu_hash_ops` table installed by `hash_native.c` or another hash implementation.
- Its slot-array format is later consumed by `flush_hash_hugepage()` in `hash_utils.c` and by backend bulk invalidation in `hash_native.c`.

## Risks
- The deposited slot array is side storage rather than the PMD itself, so ordering errors around `smp_wmb()` can expose stale or NULL metadata to flush paths.
- THP demotion and mixed page-size segments are tightly coupled; missing the explicit flush when moving from 64K-style to 4K-style hashing would leave conflicting HPTEs live.
- Repeated collision handling can loop until eviction succeeds, so backend remove semantics are part of correctness, not just performance.

## Test/Build Signals
- Compiled only when transparent hugepage support is relevant to the architecture configuration.
- Failure returns of `-1` are surfaced by `hash_page_mm()` through `hash_failure_debug()`.
- Tracepoints for hugepage updates in adjacent files provide indirect runtime visibility when THP state changes around this logic.
