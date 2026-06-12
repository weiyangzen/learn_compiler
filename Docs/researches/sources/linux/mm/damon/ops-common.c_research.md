# Research: sources/linux/mm/damon/ops-common.c

## Purpose

`ops-common.c` provides helper routines shared by DAMON virtual and physical address operation backends. It handles folio lookup, access-bit aging and young checks, hot/cold score calculation, DAMOS folio filters, and DAMON-triggered page migration.

## Important APIs/Data Structures

- Folio access helpers: `damon_get_folio()`, `damon_ptep_mkold()`, `damon_pmdp_mkold()`, `damon_folio_mkold()`, and `damon_folio_young()`.
- Scheme scoring helpers: `damon_hot_score()` and `damon_cold_score()`.
- Filter helper: `damos_folio_filter_match()` for anon, active, memcg, young, hugepage-size, and unmapped filters.
- Migration helper: `damon_migrate_pages()` groups folios by source node and migrates them asynchronously to a target node.
- `damos_ops_has_filter()` checks whether any operation-level filters are attached to a scheme.

## Control Flow

`damon_get_folio()` converts a PFN to an online LRU folio and takes a stable reference after rechecking that it still maps the same folio. Aging helpers clear young/accessed state from PTEs or PMDs, notify MMU notifiers, set DAMON-visible young state when access was observed, and mark folios idle. Folio-wide aging and young checks walk reverse mappings under a folio lock when needed.

Hot/cold scoring converts access frequency and age into a bounded DAMOS score using scheme quota weights. Filter matching evaluates folio properties and returns whether that result equals the filter's `matching` polarity; young filters also clear young state after a match.

Migration first validates the target node, disables reclaim recursion, groups folios by current NUMA node, locks migratable folios into a migration list, calls `migrate_pages()` with `MR_DAMON`, returns failed folios to the LRU, flushes pending unmaps, and restores the noreclaim flag.

## Dependencies

The file depends on page-idle flags, reverse mapping walks, MMU notifiers, leaf operation helpers for soft PFN mappings, migration APIs, memcg lookup, LRU helpers, swap/pagemap types, and DAMON core definitions. Transparent hugepage code paths are guarded by `CONFIG_TRANSPARENT_HUGEPAGE`.

## Integration Points

Virtual and physical DAMON operation backends use these helpers to sample access state and apply DAMOS filters/actions. DAMON modules that migrate pages use `damon_migrate_pages()`. Score helpers are used by scheme backends when applying quota priorities such as hot or cold reclamation/sorting.

## Risks

Folio lookup and page-table state are inherently racy; the helpers rely on references, folio locks, rmap walks, and conservative failure behavior. `damon_folio_young()` returns false if it cannot lock a mapped folio, which can under-report accesses. Young filters mutate state by marking folios old after matching. Migration ignores cpuset and mempolicy settings by design and uses non-reclaiming NOWAIT allocation, so migration can silently fall short.

## Test/Build Signals

Build signals include `CONFIG_DAMON_VADDR` or `CONFIG_DAMON_PADDR`, `PAGE_IDLE_FLAG`, and optional THP support. Runtime checks include correct aging of PTE/PMD mappings, matching filter outcomes for anon/active/memcg/young/size/unmapped cases, hot/cold score ordering, successful migration counts for valid target nodes, and safe no-op behavior for invalid PFNs, non-LRU folios, invalid target nodes, or empty lists.
