# Research: sources/linux/tools/testing/selftests/mm/migration.c

## Purpose
This harness exercises page migration entry paths by repeatedly moving pages between NUMA nodes while other threads or child processes continuously access the same memory. It covers private/shared anonymous pages, transparent huge pages, and hugetlb pages.

## Important APIs/data structures
The `migration` fixture stores worker thread IDs, child PIDs, number of threads, and two NUMA nodes. `migrate()` repeatedly calls `move_pages(..., MPOL_MF_MOVE_ALL)` for `RUNTIME` seconds. `access_mem()` loops with `FORCE_READ()` to keep faulting/accessing the migrating page.

## Control flow
Fixture setup checks NUMA availability, chooses two configured memory nodes, and allocates worker arrays. Each test maps and populates a range, starts accessors as threads for private mappings or forked children for shared mappings, calls `migrate()` to move the page back and forth, then cancels threads or kills children.

## Dependencies
It depends on libnuma, `move_pages()`, `numaif.h`, pthreads, kselftest harness, and `thp_settings.h`. THP tests require `thp_is_enabled()`. Hugetlb tests require successful `MAP_HUGETLB` allocation.

## Integration points
The file integrates with the harness timeout mechanism through `TEST_F_TIMEOUT(..., 2*RUNTIME)`. It targets kernel migration wait paths that are difficult to test without concurrent memory access.

## Risks
The test requires at least two NUMA nodes and enough CPUs to create accessors; otherwise it skips. Migration is best-effort and may need retries, with failure after `MAX_RETRIES`. Hugetlb and THP coverage depends heavily on host configuration.

## Test/build signals
Each scenario passes when `migrate()` completes for the runtime without unrecoverable `move_pages()` errors and workers are cleaned up. Missing NUMA/THP resources produce skips in relevant tests.
