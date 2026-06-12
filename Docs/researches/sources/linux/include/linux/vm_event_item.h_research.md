# Research: sources/linux/include/linux/vm_event_item.h

## Purpose
This header defines the `enum vm_event_item` indexes used by lightweight VM event counters. It is the shared taxonomy for page-in/out, reclaim, compaction, NUMA, THP, swap, KSM, zswap, stack usage, and other memory-management event statistics.

## Important APIs/data structures
- Zone expansion macros `DMA_ZONE`, `DMA32_ZONE`, `HIGHMEM_ZONE`, `DEVICE_ZONE`, and `FOR_ALL_ZONES()` generate per-zone event names only when the relevant zone type is configured.
- `enum vm_event_item` contains all event counter identifiers and ends with `NR_VM_EVENT_ITEMS`.
- Conditional items are compiled only with their owning features, such as `CONFIG_NUMA_BALANCING`, `CONFIG_MIGRATION`, `CONFIG_COMPACTION`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SWAP`, and architecture/debug options.
- Non-THP fallback macros for `THP_FILE_ALLOC`, `THP_FILE_FALLBACK`, `THP_FILE_FALLBACK_CHARGE`, and `THP_FILE_MAPPED` deliberately `BUILD_BUG()` if used without transparent huge pages.

## Control flow
There is no runtime control flow in this header. Compile-time configuration expands the enum into the event layout used by vmstat code. Counter operations elsewhere pass these enum values into per-CPU event arrays.

## Dependencies
It includes `linux/thread_info.h` for `THREAD_SIZE`, which gates debug stack usage event variants. The enum also relies on many Kconfig symbols that must match the VM code that emits and formats these counters.

## Integration points
`vmstat.h` uses `NR_VM_EVENT_ITEMS` to size per-CPU `vm_event_state` arrays and exposes count helpers keyed by this enum. `/proc/vmstat` formatting depends on this enum order matching the `vmstat_text` table in implementation code.

## Risks
Adding, removing, or reordering enum items without updating text tables and userspace expectations can mislabel statistics. Conditional compilation means a counter name may not exist in some builds; code must use feature-gated helpers or fail at compile time. Zone macro expansion can change enum offsets between configurations.

## Test/build signals
Useful build signals are allmodconfig-style builds across NUMA, THP, swap, KSM, compaction, and non-THP configurations. Runtime validation is checking `/proc/vmstat` for sane labels and verifying event increments through page fault, reclaim, swap, migration, and THP workloads.
