# Research: sources/linux/include/linux/swap.h

## Purpose
This header defines central VM reclaim and swap interfaces, including swap-file limits, swap entry reservations, swap metadata, LRU reclaim declarations, memcg swap charging hooks, and configuration stubs.

## Important APIs/Data Structures
Important definitions include swap flags, `MAX_SWAPFILES`, special swap-type ranges for hwpoison, migration, device-private memory, and PTE markers. Core structures include `union swap_header`, `struct reclaim_state`, `struct swap_extent`, `struct swap_sequential_cluster`, and `struct swap_info_struct`. APIs cover workingset tracking, LRU operations, page reclaim, kswapd lifecycle, swap cache management, swap device lookup, swap count operations, hibernation slot allocation, and memcg swap accounting.

## Control Flow
Swap setup creates `swap_info_struct` records with extents, clusters, bitmaps, and locks. Reclaim code adds folios to LRU lists, drains per-CPU LRU caches, ages workingset data, and frees pages through global or memcg reclaim. With `CONFIG_SWAP`, swap entries can be counted, duplicated, freed, and mapped to block sectors. With memcg enabled, swap charge and uncharge paths wrap internal helpers unless memcg is disabled.

## Dependencies
The header includes spinlocks, linkage, memory zones, lists, memcontrol, scheduler state, nodes, filesystems, pagemap, atomics, page flags, mempolicy UAPI definitions, and architecture page definitions. It depends on numerous forward-declared MM and block types.

## Integration Points
It integrates memory reclaim, swapfile code, hibernation, memcg, blkcg throttling, KVM zero-page swap tracking, workingset refault logic, and NUMA/sysfs node reclaim registration.

## Risks
Special swap type allocation reduces `MAX_SWAPFILES`; changing those ranges affects PTE and swapcache encoding. `swap_info_struct` locking order matters: `swap_lock` must precede the per-swap lock when both are needed. Stubbed no-swap paths return benign defaults, so callers must not treat zero swap pages as a transient condition without checking configuration.

## Test/Build Signals
Build signals include coverage with `CONFIG_SWAP`, `CONFIG_MEMCG`, `CONFIG_BLK_CGROUP`, `CONFIG_THP_SWAP`, and no-swap configurations. Runtime signals include swapon/swapoff success, stable swap counts, reclaim progress, memcg swap charging, swapcache accounting, and kswapd behavior under pressure.
