# Research: sources/linux/include/linux/migrate.h

## Purpose
This header declares Linux memory migration interfaces for folios, movable driver pages, huge pages, NUMA balancing, and device-private/device-coherent memory migration.

## Important APIs/Data Structures
Callback typedefs `new_folio_t` and `free_folio_t` allocate/free migration targets. `struct movable_operations` lets drivers isolate, migrate, and put back movable pages. Key APIs include `migrate_folio()`, `migrate_pages()`, `alloc_migration_target()`, `isolate_movable_ops_page()`, `folio_migrate_mapping()`, and `set_movable_ops()`. Device migration uses `MIGRATE_PFN_*`, `struct migrate_vma`, and `migrate_vma_*()` / `migrate_device_*()` helpers.

## Control Flow
Generic migration isolates candidate folios, allocates targets, moves mapping and flags, calls driver hooks for special movable pages, and either finalizes or puts pages back. VMA/device migration follows setup, populate destination PFNs, migrate pages, finalize.

## Dependencies
It includes `linux/mm.h`, `linux/mempolicy.h`, `linux/migrate_mode.h`, and `linux/hugetlb.h`. Availability depends heavily on `CONFIG_MIGRATION` and `CONFIG_NUMA_BALANCING`, with stubs returning `-ENOSYS`, `false`, `NULL`, or `-EAGAIN` when disabled.

## Integration Points
This header sits between core MM, compaction, memory hotplug, NUMA balancing, hugetlb, HMM/device memory, and drivers that register movable page operations.

## Risks
Migration has strict locking and LRU ownership rules, especially for `movable_operations`. PFN flag packing must preserve address bits across architectures. Callers must handle disabled-config stubs and temporary `-EAGAIN` failures.

## Test/Build Signals
Build signals include both `CONFIG_MIGRATION=y` and stub builds. Runtime signals include compaction success, memory-hotplug offlining, NUMA balancing migrations, HMM/device migration tests, and absence of page refcount/LRU warnings.
