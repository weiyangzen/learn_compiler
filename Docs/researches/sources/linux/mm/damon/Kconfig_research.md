# Research: sources/linux/mm/damon/Kconfig

## Purpose

`Kconfig` defines the build-time feature switches for DAMON, its address-space operation backends, user interfaces, modules, and KUnit tests.

## Important APIs/Data Structures

- `DAMON` enables the core Data Access Monitoring framework.
- `DAMON_DEBUG_SANITY` adds extra internal sanity checks.
- `DAMON_KUNIT_TEST`, `DAMON_VADDR_KUNIT_TEST`, and `DAMON_SYSFS_KUNIT_TEST` enable test suites.
- `DAMON_VADDR` and `DAMON_PADDR` select virtual and physical address monitoring operations and both select `PAGE_IDLE_FLAG`.
- `DAMON_SYSFS` enables the sysfs control interface.
- `DAMON_RECLAIM`, `DAMON_LRU_SORT`, and `DAMON_STAT` build physical-address based DAMON modules.
- `DAMON_STAT_ENABLED_DEFAULT` controls default enablement for DAMON_STAT.

## Control Flow

The menu starts with the core `DAMON` bool. Backends and interfaces depend on the core, and physical-address modules depend on `DAMON_PADDR`. Test options are gated by KUnit and default to `KUNIT_ALL_TESTS` where appropriate. The selected config symbols drive `mm/damon/Makefile` object inclusion.

## Dependencies

The configuration depends on broader kernel symbols including `MMU`, `SYSFS`, `KUNIT`, and `PAGE_IDLE_FLAG`. Module features use the physical-address operation backend rather than defining independent monitoring operations.

## Integration Points

`mm/damon/Makefile` consumes these symbols to include `core.o`, operation backends, sysfs code, and module implementations. Users and distro configs use these options to decide whether DAMON is a core framework only, exposes a sysfs ABI, or runs built-in policy modules such as reclaim and LRU sorting.

## Risks

The default selections enable `DAMON_VADDR`, `DAMON_PADDR`, and `DAMON_SYSFS` when `DAMON` is enabled, increasing build surface unless configs opt out. `DAMON_DEBUG_SANITY` explicitly adds overhead and is intended for development. Modules that depend on `DAMON_PADDR` are unavailable if physical-address operations or MMU support are disabled.

## Test/Build Signals

Build signals are visible in `.config` and object inclusion from `mm/damon/Makefile`. KUnit coverage is controlled by the three test symbols. Expected compile matrices include core-only, core plus vaddr/paddr backends, sysfs-enabled builds, and module-enabled builds for reclaim, LRU sort, and statistics.
