# Research: sources/linux/mm/damon/tests/core-kunit.h

## Purpose
This header contains conditional KUnit tests for DAMON core behavior, compiled when `CONFIG_DAMON_KUNIT_TEST` is enabled. It validates core region, target, operation registration, attribute, DAMOS quota/filter, commit, and region-splitting logic.

## Important APIs/Data Structures
- Tests exercise `struct damon_ctx`, `struct damon_target`, `struct damon_region`, `struct damos`, `struct damos_quota`, `struct damos_quota_goal`, `struct damos_filter`, and `struct damos_migrate_dests`.
- Helper functions count targets, fetch the Nth region, allocate test targets, and set up migration destinations.
- The suite is registered as `damon` through `kunit_test_suite()`.

## Control Flow
Each `KUNIT_CASE` creates small in-memory DAMON objects, invokes a core helper, then checks fields and list state with KUnit expectations. The suite covers allocation/destruction, aggregation reset, split/merge behavior, operation registration, `damon_set_regions()`, access-rate conversion, monitoring-result update, attribute validation, moving sums, quota goal commits, filter commits, scheme commits, target-region commits, context commits, filter default reject behavior, minimum-region application, and last-region detection.

## Dependencies
The header depends on `<kunit/test.h>` and on being included from a DAMON core compilation unit that exposes internal functions and globals. It also depends on allocation helpers such as `kmalloc_objs()` and DAMON list iteration macros.

## Integration Points
The tests provide regression coverage for behavior consumed by all listed DAMON users: paddr/vaddr operation files, reclaim/stat modules, and sysfs conversion. Because it is a header included into implementation code, it can test static or internal symbols that would not be exported to a separate test module.

## Risks
The tests mutate global operation registration state under `damon_ops_lock`, so cleanup must preserve the previous state. Some allocation paths skip tests on allocation failure, which avoids false failures but can reduce coverage. The tests validate core mechanics rather than full integration with real page tables or sysfs files.

## Test/Build Signals
The direct signal is a passing KUnit suite named `damon` when `CONFIG_DAMON_KUNIT_TEST=y`. Compile success also confirms that internal DAMON symbols and structure fields used by the tests remain compatible.
