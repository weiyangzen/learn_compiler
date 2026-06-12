# Research: sources/linux/include/linux/swap_cgroup.h

## Purpose
This header exposes swap cgroup ownership tracking for swap entries. It records and clears the memory cgroup ID associated with swap-backed folios when both memory cgroups and swap are enabled.

## Important APIs/Data Structures
The API consists of `swap_cgroup_record()`, `swap_cgroup_clear()`, `lookup_swap_cgroup_id()`, `swap_cgroup_swapon()`, and `swap_cgroup_swapoff()`. The disabled configuration provides static inline no-op or zero-return stubs.

## Control Flow
During swapon, swap cgroup metadata is initialized for the swap type and maximum page count. When a folio is swapped out, its cgroup ID can be recorded for a swap entry. Clearing returns the previous ID and handles a number of entries. Swapoff tears down the metadata for the type.

## Dependencies
The header includes `linux/swap.h`, inheriting `swp_entry_t`, `struct folio`, and swap configuration definitions. Real declarations are gated by `CONFIG_MEMCG && CONFIG_SWAP`.

## Integration Points
It integrates swapfile management with memory cgroup accounting. The lookup API lets fault-in and accounting code attribute swap entries to the correct memory cgroup.

## Risks
The stubs make cgroup ownership appear as ID zero when disabled, so callers must rely on configuration gates or tolerate uncharged behavior. Correct `nr_ents` handling is important for large folios or clustered swap entries.

## Test/Build Signals
Build signals include both enabled and disabled memcg/swap combinations. Runtime signals include correct cgroup ID lookup after swapout, metadata cleanup on swapoff, and no accounting leaks under memcg reclaim.
