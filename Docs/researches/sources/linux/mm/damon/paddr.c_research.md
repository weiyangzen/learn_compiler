# Research: sources/linux/mm/damon/paddr.c

## Purpose
This file implements DAMON operations for the physical address space and registers them as `DAMON_OPS_PADDR`. It samples physical pages through folio idle/young state, then applies DAMOS actions such as pageout, LRU activation/deactivation, migration, and statistics over physical-address regions.

## Important APIs/Data Structures
- `damon_pa_phys_addr()` and `damon_pa_core_addr()` convert between DAMON core addresses and physical addresses using `ctx->addr_unit`.
- `damon_pa_prepare_access_checks()` chooses `r->sampling_addr` for each region and marks the corresponding folio old with `damon_folio_mkold()`.
- `damon_pa_check_accesses()` tests whether sampled folios became young and updates `struct damon_region` access rates.
- `damon_pa_apply_scheme()` dispatches `struct damos` actions to pageout, LRU priority changes, migration, or stat-only filtering.
- `damos_pa_filter_out()` evaluates ops-layer folio filters before applying a scheme.
- The registered `struct damon_operations` supplies access-check callbacks, scheme action dispatch, and scheme scoring.

## Control Flow
Initialization builds a `struct damon_operations` with id `DAMON_OPS_PADDR` and registers it from `subsys_initcall()`. During monitoring, DAMON first calls the prepare callback to pick region sample addresses and clear age information. The check callback then reuses a cached folio result when adjacent regions land in the same folio, otherwise it calls `damon_pa_young()` and updates the region's access counters. When a DAMOS scheme matches a region, `damon_pa_apply_scheme()` scans folios in the physical range and performs the selected action.

## Dependencies
The code depends on DAMON core types and helpers from `<linux/damon.h>` indirectly through `ops-common.h`, folio/page APIs, page idle/young tracking, LRU isolation, reclaim, migration, rmap, swap, memory-tier, and `../internal.h`. Physical addresses are translated through `PHYS_PFN()` and folios are obtained with `damon_get_folio()`.

## Integration Points
`DAMON_OPS_PADDR` is consumed by DAMON users such as the sysfs interface, `damon_reclaim`, and `damon_stat`. DAMOS actions integrate with `reclaim_pages()`, `folio_activate()`, `folio_deactivate()`, and `damon_migrate_pages()`. Scheme scores use shared `damon_cold_score()` and `damon_hot_score()` helpers.

## Risks
Physical range scanning can be expensive for large regions, so filters, quotas, and `addr_unit` scaling are important. The file caches the last checked address and folio size in static variables, which assumes serial DAMON callback execution. `s->last_applied` suppresses duplicate folio work but must be handled carefully because folio references are dropped during iteration. Address-unit conversion must reject zero elsewhere, because division by `addr_unit` is used here.

## Test/Build Signals
Build coverage comes from `CONFIG_DAMON_PADDR` and DAMON core registration. Runtime signals include successful registration of `paddr` in `avail_operations`, working `damon_reclaim`/`damon_stat`, and DAMOS stat counters moving for physical-address schemes. Related core behavior is covered indirectly by DAMON KUnit tests for operations registration, filters, quotas, and region mechanics.
