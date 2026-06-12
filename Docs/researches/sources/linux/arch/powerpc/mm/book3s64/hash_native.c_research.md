# Research: sources/linux/arch/powerpc/mm/book3s64/hash_native.c

## Purpose
Implements the native bare-metal hash-page-table backend for Book3S64. This file is the low-level provider behind `mmu_hash_ops`, covering HPTE insertion, eviction, protection updates, invalidation, batched flushes, and full table teardown.

## Important APIs/Data Structures
- `hpte_init_native()`: publishes all native backend hooks into `mmu_hash_ops`.
- `native_hpte_insert()`, `native_hpte_remove()`, `native_hpte_updatepp()`, `native_hpte_invalidate()`, and `native_hpte_removebolted()`: the core backend operations.
- `native_flush_hash_range()`: batch invalidation path used by `hash_tlb.c`.
- `native_hugepage_invalidate()`: THP-specific bulk invalidation using the deposited slot array.
- `native_tlbie_lock`, `struct hash_pte`, and `htab_address`: core synchronization and table state.

## Control Flow
Callers from higher-level hash code enter through `mmu_hash_ops`. Insertion scans an eight-entry PTEG, locks a free `hash_pte`, writes the R half, then publishes the V half with the valid bit as the final step. Protection updates and invalidations first check whether the targeted HPTE still matches the expected AVPN, then update or clear it under the per-entry lock, followed by `tlbie` or `tlbiel` invalidation. Batched range flushing walks the current CPU's `ppc64_tlb_batch`, invalidates all matching HPTEs, and then emits either local or global TLB invalidates with the required barrier sequence. For crash or kexec cleanup, `native_hpte_clear()` decodes every live HPTE, clears it, and flushes the corresponding translation without relying on normal locking.

## Dependencies
- Serves `hash_utils.c`, `hash_64k.c`, `hash_hugepage.c`, `hash_pgtable.c`, and `hash_tlb.c` through the shared `mmu_hash_ops` structure.
- Reads global page-size metadata from `mmu_psize_defs[]` and hash-table geometry from `htab_hash_mask` and `htab_address`, all initialized in `hash_utils.c`.
- Uses per-CPU batch state exported from `hash_tlb.c`.

## Integration Points
- `hash__early_init_mmu()` in `hash_utils.c` selects this backend on native hash systems by calling `hpte_init_native()`.
- Hugepage flushing in `hash_utils.c` dispatches to `native_hugepage_invalidate()` when present.
- Strict kernel RWX updates in `hash_pgtable.c` rely on `native_hpte_updateboltedpp()` for bolted linear-map entries.

## Risks
- Ordering and barrier discipline are critical; a valid bit published before the R half or before `ptesync` would expose malformed translations to hardware.
- The code contains CPU-generation-specific TLB invalidation fixups, so architectural feature mismatches can become correctness bugs, not just performance problems.
- Crash-time cleanup deliberately avoids some normal locking, which is pragmatic but assumes single-CPU or failure-mode execution constraints hold.

## Test/Build Signals
- Only active when the native hash MMU backend is selected during early init.
- `trace_tlbie()` instrumentation and explicit WARN or panic paths provide runtime diagnostics.
- Successful initialization is observable indirectly because `mmu_hash_ops` becomes fully populated and higher-level hash paths stop panicking about missing backend hooks.
