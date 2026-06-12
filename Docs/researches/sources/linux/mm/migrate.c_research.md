# Research: sources/linux/mm/migrate.c

## Purpose

`migrate.c` implements the core Linux folio/page migration engine. It moves anonymous, page-cache, hugetlb, movable-ops, and NUMA-misplaced folios from one physical location to another while preserving mappings, flags, accounting, rmap state, memcg ownership, and filesystem-private metadata where possible.

The file supports memory compaction, memory hotplug/offlining, soft-offline and memory-failure flows, NUMA policy `move_pages(2)`, automatic NUMA balancing, demotion/promotion, hugetlb migration, buffer-head backed filesystems, and special movable pages such as balloon or zsmalloc pages.

## Important APIs and Data Structures

- `set_movable_ops()` registers `struct movable_operations` callbacks for selected page types (`PGTY_offline`, `PGTY_zsmalloc`).
- `isolate_movable_ops_page()`, `putback_movable_pages()`, and `isolate_folio_to_list()` isolate and restore migration candidates from LRU, hugetlb, or movable-ops ownership.
- `remove_migration_ptes()`, `migration_entry_wait()`, `migration_entry_wait_huge()`, and `pmd_migration_entry_wait()` restore or wait on migration PTE/PMD entries.
- `folio_migrate_mapping()`, `migrate_huge_page_move_mapping()`, `folio_migrate_flags()`, `migrate_folio()`, `buffer_migrate_folio()`, `buffer_migrate_folio_norefs()`, and `filemap_migrate_folio()` are exported helpers used by filesystems and swap/page-cache code.
- `migrate_pages()` is the primary batch migration API. It takes a source list plus `new_folio_t` and `free_folio_t` callbacks and returns an error or the number of folios not migrated.
- `alloc_migration_target()` allocates migration destinations based on `struct migration_target_control`.
- Under `CONFIG_NUMA_MIGRATION`, `move_pages(2)` is implemented through `kernel_move_pages()`, `do_pages_move()`, and `do_pages_stat()`.
- Under `CONFIG_NUMA_BALANCING`, `migrate_misplaced_folio_prepare()` and `migrate_misplaced_folio()` handle fault-driven NUMA migration.
- `struct migrate_pages_stats` accumulates base-page successes/failures, THP successes/failures/splits, and large-folio split counts.

## Control Flow

The normal migration path starts with an already isolated list of folios. `migrate_pages()` first peels off hugetlb folios via `migrate_hugetlbs()`, then processes non-hugetlb folios in batches limited by `NR_MAX_BATCHED_MIGRATION`.

For non-hugetlb folios, `migrate_pages_batch()` first tries to unmap source folios with `migrate_folio_unmap()`. That function allocates a destination folio, locks source and destination, waits for writeback only in full synchronous mode, preserves anon-vma references, installs migration entries through `try_to_migrate()`, and records old mapped/mlocked state in the destination folio private field. Successfully unmapped source and destination folios move to paired temporary lists.

After a batched TLB flush, `migrate_folios_move()` calls `migrate_folio_move()` for each pair. The move stage invokes `move_to_new_folio()`, which dispatches to filesystem `a_ops->migrate_folio`, the generic filemap/buffer-head migration helpers, or the fallback path. On success the destination is added to LRU, migration PTEs are replaced with mappings to the new folio, metadata and flags are transferred, and source references are dropped. On retryable `-EAGAIN`, state is left recorded for another pass; on permanent failure the source and destination are restored and the source is returned to the caller's failure list.

Synchronous migration first makes several asynchronous attempts, then retries failures one-by-one in the requested synchronous mode. Large folios and THPs may be split when unsupported, partially mapped, or when allocation fails and the caller allows splitting. Hugetlb migration has a separate `unmap_and_move_huge_page()` path with hugetlb rmap locking rules.

`move_pages(2)` resolves user addresses to folios, checks task permissions and cpuset/node constraints, groups requests by target node, isolates eligible folios, calls `migrate_pages()`, and writes per-address status back to userspace. The statistics mode skips migration and reports current NUMA nodes or per-address errors.

## Dependencies

This file depends on rmap (`try_to_migrate`, `rmap_walk`), swap and swapcache helpers, xarray page-cache storage, buffer heads, KSM, hugetlb, memcg accounting, cpusets, mempolicy, security hooks, page owner/tagging, writeback state, compaction, TLB/cache flush helpers, and tracepoints from `trace/events/migrate.h`.

Configuration gates are significant: `CONFIG_BUFFER_HEAD`, `CONFIG_HUGETLB_PAGE`, `CONFIG_ARCH_ENABLE_THP_MIGRATION`, `CONFIG_NUMA_MIGRATION`, and `CONFIG_NUMA_BALANCING` each enable major branches.

## Integration Points

- Filesystems integrate by providing `address_space_operations->migrate_folio`; otherwise the generic fallback only migrates clean folios after releasing private data.
- Compaction, memory hotplug, demotion, memory failure, and long-term pin mitigation call `migrate_pages()` with different reasons and migration modes.
- Page fault paths wait on migration entries through `migration_entry_wait*()` helpers.
- NUMA policy code exposes migration and node status through `move_pages(2)`.
- NUMA balancing isolates misplaced folios under PTL, allocates destination folios on preferred nodes, and records NUMA migration counters.
- Movable page owners such as ballooning and zsmalloc plug into the migration core with `struct movable_operations`.

## Risks

The core risks are lock ordering, stale references, and accounting mismatches. Migration temporarily removes CPU mappings, freezes folio refcounts, manipulates xarray or swapcache entries, and transfers flags while racing with reclaim, writeback, faults, truncation, KSM, LRU batching, and filesystem-private data users. Retry handling must keep paired source/destination lists synchronized, especially when THPs split or allocations fail. Incorrect restoration of migration PTEs can expose wrong writability, dirty, young, soft-dirty, UFFD-WP, or anon-exclusive state. Movable-ops pages are especially sensitive because owner callbacks control isolation and migration lifetime.

## Test and Build Signals

Build coverage depends heavily on MM configuration combinations: THP migration, hugetlb, NUMA migration, NUMA balancing, buffer heads, swap, KSM, memory hotplug, and compaction should all be compiled. Runtime signals include `move_pages(2)` behavior, compaction success/failure, memory offlining, hugetlb migration, NUMA balancing counters, `PGMIGRATE_*` and `THP_MIGRATION_*` vm events, and `trace_mm_migrate_pages*` tracepoints. Stress tests should include dirty page-cache folios, buffer-head backed mappings, mlocked mappings, pinned pages, THP split/fallback paths, hugetlb pages, and concurrent faults while migration entries are installed.
