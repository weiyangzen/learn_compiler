# Research: sources/linux/mm/damon/sysfs-schemes.c

## Purpose
This file implements the DAMON sysfs `schemes` subtree and translates sysfs scheme configuration into DAMOS `struct damos` objects. It also exports runtime scheme statistics, tried-region snapshots, quota goals, effective quotas, filters, watermarks, access patterns, and migration destinations.

## Important APIs/Data Structures
- `struct damon_sysfs_scheme` owns per-scheme kobjects for `access_pattern`, `dests`, `quotas`, `watermarks`, `core_filters`, `ops_filters`, `filters`, `stats`, and `tried_regions`.
- `struct damon_sysfs_stats` mirrors DAMOS counters such as tried/applied sizes, ops-filter-passed bytes, quota exceeds, and snapshots.
- `struct damon_sysfs_scheme_filter` represents sysfs filters, including type, matching/allow policy, memcg path, address range, hugepage-size range, and target index.
- Quota objects include time/size/reset limits, weight knobs, quota goal tuner, effective size, and goal entries.
- Exported functions include `damon_sysfs_add_schemes()`, `damon_sysfs_schemes_update_stats()`, `damos_sysfs_populate_region_dir()`, `damon_sysfs_schemes_clear_regions()`, `damos_sysfs_set_quota_scores()`, and `damos_sysfs_update_effective_quotas()`.

## Control Flow
Writing `nr_schemes` creates numbered scheme directories and their child kobjects. When a DAMON context is built, `damon_sysfs_add_schemes()` iterates those directories, calls `damon_sysfs_mk_scheme()`, converts access pattern, action, apply interval, quotas, watermarks, filters, migration destinations, and snapshot limit into `struct damos`, then attaches each scheme to the context. Runtime commands from `sysfs.c` call back into this file to commit quota goals, refresh counters, copy effective quotas, clear tried-region directories, or populate tried-region entries during a DAMOS walk.

## Dependencies
The file depends on DAMON core/DAMOS APIs, kobject sysfs APIs, slab allocation, NUMA definitions, memcg iteration and path lookup when `CONFIG_MEMCG` is enabled, and common declarations from `sysfs-common.h`.

## Integration Points
`sysfs.c` owns high-level kdamond commands and calls the exported scheme functions. The DAMON core consumes the generated `struct damos` objects. `paddr.c` and `vaddr.c` interpret action and filter choices at operation time. Userspace interacts through `/sys/kernel/mm/damon/admin/kdamonds/*/contexts/*/schemes`.

## Risks
The scheme tree has many kobjects and error paths; partial directory creation must unwind correctly. Some invalid input is deferred until conversion time, such as address range order, hugepage-size range order, and memcg path resolution. `damon_sysfs_add_schemes()` returns `-ENOMEM` even for some conversion validation failures where `damon_sysfs_mk_scheme()` returns `NULL`. Tried-region population increments `nr_regions` before and during kobject naming, so region numbering/count semantics require care. Memcg path matching depends on online memcgs and can fail after userspace writes a path.

## Test/Build Signals
Build signals include successful linkage with `sysfs.c` through `sysfs-common.h`. Runtime signals include creation of scheme directories, valid conversion on `state=on` or `state=commit`, updating stats/effective quotas, and tried-region entries appearing after update commands. Core KUnit tests cover DAMOS quota, filter, migration-destination, and commit behavior that this file relies on.
