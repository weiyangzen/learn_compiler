# Research: sources/linux/mm/cma_sysfs.c

## Purpose

`cma_sysfs.c` exposes basic CMA area statistics under the MM sysfs hierarchy. It provides read-only page counters for allocation success, allocation failure, release success, total pages, and currently available pages.

## Important APIs/Data Structures

- `cma_sysfs_account_success_pages()`, `cma_sysfs_account_fail_pages()`, and `cma_sysfs_account_release_pages()` update per-area atomic counters.
- `struct cma_kobject` embeds the kobject and holds the back pointer to `struct cma`.
- Read-only attributes are created via `CMA_ATTR_RO()` for `alloc_pages_success`, `alloc_pages_fail`, `release_pages_success`, `total_pages`, and `available_pages`.
- `cma_ktype` supplies release handling, sysfs ops, and default attribute groups.

## Control Flow

At `subsys_initcall`, `cma_sysfs_init()` creates a `cma` directory under `mm_kobj`. It then allocates a `struct cma_kobject` for each registered CMA area, links it to the area, and adds a named kobject using the CMA area name. Attribute show functions recover the `struct cma` from the kobject and emit the requested value. On initialization failure, already-added area kobjects and the root kobject are put.

The accounting functions are called by `cma.c` after allocation or release outcomes and simply add page counts to atomics.

## Dependencies

The file depends on sysfs kobject infrastructure, `mm_kobj`, slab allocation, atomic64 counters in `struct cma`, and the global CMA registry. It is compiled only with `CONFIG_CMA_SYSFS`.

## Integration Points

The CMA core invokes the accounting functions on successful allocation, failed allocation, and release. Userspace can read the resulting files under `/sys/kernel/mm/cma/<area>/`. The file uses `struct cma` internals from `cma.h` but does not perform allocations itself.

## Risks

`available_pages_show()` reads `available_count` without taking the CMA lock, so it is a lightweight diagnostic value rather than a synchronized snapshot. Initialization failure paths depend on every previously created `cma->cma_kobj` being valid. Names must be suitable as kobject names; duplicate or malformed CMA names could produce sysfs creation errors.

## Test/Build Signals

Build signals include `CONFIG_CMA_SYSFS` and successful linkage of `mm_kobj` and CMA accounting functions. Runtime signals include creation of `/sys/kernel/mm/cma`, one child per registered CMA area, monotonic allocation/release counters after CMA activity, and cleanup through `cma_kobj_release()` on initialization errors.
