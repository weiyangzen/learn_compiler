# Research: sources/linux/include/linux/ksm.h

## Purpose
This header declares Kernel Samepage Merging interfaces for marking mergeable memory, tracking KSM zero pages, process lifecycle hooks, and reverse-map/migration helpers.

## Important APIs/Data Structures
Enabled APIs include `ksm_madvise()`, `ksm_vma_flags()`, merge-any enable/disable helpers, `ksm_disable()`, `__ksm_enter()`, `__ksm_exit()`, `ksm_might_need_to_copy()`, `rmap_walk_ksm()`, `folio_migrate_ksm()`, `collect_procs_ksm()`, `ksm_process_profit()`, and `ksm_process_mergeable()`.
Inline helpers manage KSM zero-page accounting through `ksm_zero_pages`, `mm->ksm_zero_pages`, `ksm_map_zero_page()`, `ksm_might_unmap_zero_page()`, `mm_ksm_zero_pages()`, `ksm_fork()`, `ksm_execve()`, and `ksm_exit()`.

## Control Flow
Memory advice or merge-any state marks VMAs/mm as mergeable. Fork and exec/exit hooks enroll or remove address spaces from KSM scanning. Fault, swap, rmap, and migration paths call helpers to preserve correctness of merged pages and zero-page accounting.

## Dependencies
It depends on bitops, mm/VMA types, pagemap, rmap, scheduler structures, PTE helpers, and `CONFIG_KSM`/`CONFIG_MMU`.

## Integration Points
KSM integrates with `madvise`, process lifecycle, page faults, swap-in behavior, reverse mapping, folio migration, OOM/process collection, and memory statistics.

## Risks
Zero-page accounting reuses the dirty PTE bit to identify KSM zero pages and must stay consistent. Swap-in of formerly KSM pages may need copies to avoid anon-vma mismatches. Disabled builds return success/no-op in many places, so callers must not depend on KSM side effects unless configured.

## Test/Build Signals
Tests should cover madvise merge/unmerge, merge-any enable/disable, fork/exec/exit enrollment, zero-page map/unmap counters, swap-in copy behavior, rmap walking, migration, and disabled-config stubs.
