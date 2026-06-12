# Research: sources/linux/mm/hwpoison-inject.c

## Purpose
`hwpoison-inject.c` provides a debugfs module for software injection and removal of hardware-poison memory failures by PFN. It is intended for testing memory-failure handling without requiring real hardware error status.

## Important APIs and Data Structures
The debugfs files are created under `hwpoison/`: `corrupt-pfn`, `unpoison-pfn`, `corrupt-filter-enable`, `corrupt-filter-dev-major`, `corrupt-filter-dev-minor`, `corrupt-filter-flags-mask`, `corrupt-filter-flags-value`, and, with `CONFIG_MEMCG`, `corrupt-filter-memcg`. The injection path uses `memory_failure(pfn, MF_SW_SIMULATED)`, and unpoisoning uses `unpoison_memory()`. Filtering is implemented by `hwpoison_filter_dev()`, `hwpoison_filter_flags()`, `hwpoison_filter_task()`, and the registered aggregate `hwpoison_filter()`.

## Control Flow
Module initialization creates the debugfs directory/files and registers `hwpoison_filter()` with memory-failure code. Writing a PFN to `corrupt-pfn` requires `CAP_SYS_ADMIN`, validates the PFN, derives the folio, optionally shakes the folio onto LRU/freeable state, applies enabled filters, logs the target PFN, and calls `memory_failure()`. `-EOPNOTSUPP` is converted to success for injection testing. Writing to `unpoison-pfn` requires the same capability and calls `unpoison_memory()`. Module exit disables filtering, unregisters the filter, and removes debugfs entries.

## Dependencies
The file depends on debugfs, module infrastructure, page/folio helpers, swap/page-cache mapping helpers, hugetlb checks, page flags, optional memcg support, and declarations in `internal.h` for `shake_folio()`, `hwpoison_filter_register()`, and `hwpoison_filter_unregister()`.

## Integration Points
The module integrates with `mm/memory-failure.c` through `memory_failure()`, `unpoison_memory()`, and the filter registration callbacks declared in `internal.h`. Test harnesses or administrators interact through debugfs. The memcg filter allows tests to confine poisoning to a cgroup inode when `CONFIG_MEMCG` is available.

## Risks
The filter checks are explicitly racy before `memory_failure()` revalidates under stronger locking, so callers must treat them as a test-scoping aid rather than a security boundary. The device filter requires a mapping and host inode; anonymous or unmapped pages fail the filter. Non-LRU pages are mostly unsupported unless they are HugeTLB or free buddy pages. The debugfs interface is privileged but still dangerous because it can trigger task killing and memory offlining behavior.

## Test and Build Signals
The file builds as a module with `module_init()` and `module_exit()` and reports `MODULE_DESCRIPTION("HWPoison pages injector")`. Functional signals are the presence of `/sys/kernel/debug/hwpoison/*`, successful writes to `corrupt-pfn`/`unpoison-pfn`, and memory-failure logs. `CONFIG_MEMCG` changes both the available debugfs filter file and the `hwpoison_filter_task()` implementation.
