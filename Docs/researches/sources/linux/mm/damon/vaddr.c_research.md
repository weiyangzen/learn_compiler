# Research: sources/linux/mm/damon/vaddr.c

## Purpose
This file implements DAMON operations for virtual address spaces and registers both `DAMON_OPS_VADDR` and `DAMON_OPS_FVADDR`. It samples process address spaces, follows VMA layout changes, and applies DAMOS actions through madvise, migration, or stat-only filtering.

## Important APIs/Data Structures
- `damon_get_task_struct()` and `damon_get_mm()` resolve a DAMON target PID to a referenced task/mm.
- `__damon_va_three_regions()` simplifies a process address space to three mapped ranges by excluding the two largest unmapped gaps.
- Page-walk callbacks mark sampled PTE/PMD/hugetlb entries old and later test whether they became young.
- `damos_va_filter_out()` evaluates ops-layer filters using direct page-table access for young filters.
- `damos_va_migrate()` walks a virtual range, isolates folios, and migrates them to either `target_nid` or weighted destination lists.
- `damon_va_apply_scheme()` maps DAMOS actions to `do_madvise()`, migration, or stat gathering.

## Control Flow
For normal vaddr monitoring, init sets target regions from the target's current VMAs if users did not provide regions. Periodic update recomputes the three-region layout. Each sampling cycle marks a sampled address old, then later checks PTE/PMD/hugetlb young and idle state and updates region access rates. Scheme application dispatches to madvise for WILLNEED/COLD/PAGEOUT/HUGEPAGE/NOHUGEPAGE, migration for hot/cold migrate actions, or page-table walking stats for `DAMOS_STAT`. The fixed-vaddr ops reuse most callbacks but skip automatic region init/update.

## Dependencies
The file depends on task/mm lifetime APIs, mmap locking, pagewalk, PTE/PMD/hugetlb helpers, MMU notifiers, page idle state, madvise support when enabled, folio LRU isolation and migration, and DAMON common operation helpers.

## Integration Points
Registered ops are selected by sysfs contexts and other DAMON users. Targets with PIDs are cleaned up by `put_pid()` through `cleanup_target`. Scheme actions integrate with the memory-management subsystem via `do_madvise()` and `damon_migrate_pages()`. The file includes `tests/vaddr-kunit.h` for static-helper coverage.

## Risks
VMA layout can change concurrently, requiring careful mmap locking and tolerant update behavior. Page-table walks can be expensive and architecture/configuration dependent, especially with transparent huge pages or hugetlb. Some actions are compiled to no-ops if advice syscalls are disabled. Migration destination weighting depends on valid destination arrays and nonzero weights. Static caching of last sampled address is target-aware only through the `same_target` flag.

## Test/Build Signals
Build signals include successful registration of `vaddr` and `fvaddr` in DAMON available operations. KUnit coverage in `tests/vaddr-kunit.h` checks three-region extraction and region application. Runtime signals include sysfs `avail_operations` listing `vaddr`/`fvaddr`, successful PID-target monitoring, and scheme counters changing for virtual-address schemes.
