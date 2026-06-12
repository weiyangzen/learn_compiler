# Research: sources/linux/mm/swapfile.c

## Purpose

`swapfile.c` owns swap device lifecycle and swap-slot allocation. It implements swapon/swapoff, per-device cluster lists, per-CPU and global cluster allocation, swap count increment/decrement/freeing, discard/reclaim work, swap extent mapping, hibernation swap helpers, `/proc/swaps`, and system swap accounting.

## Important APIs/Data Structures

- Global state: `swap_info[MAX_SWAPFILES]`, `nr_swapfiles`, `swap_lock`, `swap_active_head`, `swap_avail_head`, `nr_swap_pages`, `total_swap_pages`, `swapfile_maximum_size`, and `nr_rotate_swap`.
- Allocation state: `struct swap_cluster_info`, per-device free/nonfull/frag/full/discard cluster lists, `struct percpu_swap_cluster`, optional HDD `global_cluster`, and `SWAP_USAGE_OFFLIST_BIT` embedded in `si->inuse_pages`.
- Swap table management: `swap_table_alloc()`, `swap_table_free()`, `swap_cluster_alloc_table()`, `swap_cluster_free_table()`, and count overflow `extend_table`.
- Slot lifecycle APIs: `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, `swap_put_entries_direct()`, `swap_dup_entry_direct()`, `__swap_cluster_free_entries()`, `swp_swapcount()`, `swap_entry_swapped()`, and `folio_free_swap()`.
- Device lifecycle/syscalls: `SYSCALL_DEFINE2(swapon)`, `SYSCALL_DEFINE1(swapoff)`, `alloc_swap_info()`, `enable_swap_info()`, `try_to_unuse()`, and `swapfile_init()`.
- Extent and info helpers: `add_swap_extent()`, `setup_swap_extents()`, `swap_folio_sector()`, `swapdev_block()`, `si_swapinfo()`, and `/proc/swaps` seq operations.

## Control Flow

Swapon allocates or reuses a `swap_info_struct`, opens the target, validates permissions and inode state, rejects unsupported mappings, reads and validates the swap header, sets up swap extents, builds cluster metadata, allocates memcg and zeromap state, configures block-device/discard/SSD flags, initializes zswap, marks the inode `S_SWAPFILE`, assigns priority, publishes the file pointer, resurrects the percpu reference, sets `SWP_WRITEOK`, and adds the device to active and available priority lists. Error unwind reverses each initialized resource and clears `SWP_USED` only after cleanup.

Slot allocation starts in `folio_alloc_swap()`. It validates locked/uptodate folios and large-order constraints, locks the per-CPU cluster state, tries `swap_alloc_fast()` with the current CPU's cluster, then `swap_alloc_slow()` across available devices. Slow allocation rotates the priority list, references each live device, and calls `cluster_alloc_swap_entry()`. Cluster allocation prefers current HDD cluster or per-CPU SSD cluster, then free/nonfull clusters, optional reclaim of full clusters, fragment clusters, and finally order-0 stealing from higher-order clusters. `__swap_cluster_alloc_entries()` stores swap-cache PFN entries for folios or shadow placeholders for hibernation, updates cluster count/order, and decrements global free pages.

Freeing and count changes are cluster-serialized. `folio_dup_swap()` and `swap_dup_entry_direct()` increment counts, allocating `extend_table` on inline count overflow. `folio_put_swap()` and `swap_put_entries_direct()` decrement counts and batch-free slots whose last non-cache reference is gone. `__swap_cluster_free_entries()` clears table entries to NULL, uncharges memcg swap, invalidates zswap/zeromap/architecture state, updates `nr_swap_pages` and `inuse_pages`, and moves the cluster to free, discard, or nonfull lists.

Swapoff first finds the active device, reserves enough memory, clears `SWP_WRITEOK`, removes it from allocation lists and global totals, waits for in-flight allocation cluster locks, and calls `try_to_unuse()`. `try_to_unuse()` asks shmem to unuse entries, scans process VMAs converting swap PTEs back to pages, scans residual swap-cache entries, and retries while entries remain. After success, swapoff kills the percpu reference, waits for RCU and completion, flushes work, clears per-CPU cluster pointers, destroys extents/zswap/memcg/zeromap/cluster metadata, clears `S_SWAPFILE`, closes the file, and clears `SWP_USED`.

## Dependencies

The file depends on swap table encoding, swap cache helpers, page-table swap entry conversion, shmem unuse, rmap/KSM, memcg swap accounting, zswap, block discard and stable-write properties, filesystem swap activation, security capability checks, hibernation, procfs, percpu refs, RCU, workqueues, and architecture swap invalidation/restoration hooks.

## Integration Points

`swap_state.c` uses the slot state created here to add/remove swap-cache folios. Fault paths use `get_swap_device()`, `swp_swapcount()`, and direct duplicate/put helpers around page-table entries. Reclaim calls `folio_alloc_swap()` for swapout and `folio_free_swap()` to reclaim cache-only slots. Hibernation uses dedicated slot allocation/free and swap device discovery helpers. Filesystems provide swap extents through `swap_activate()` or generic swapfile activation.

## Risks

- Swapoff races dominate the design: callers must hold a device ref, folio lock, page-table lock, RCU read section, or equivalent before using entries.
- Cluster list flags and list membership must stay synchronized; stale flags can make allocators use discard/full/free clusters incorrectly.
- Per-CPU cluster caches can point at devices being removed until flushed after the percpu ref is killed.
- Count overflow depends on `extend_table`; atomic allocation failure can propagate to PTE duplication.
- Large-order allocation is limited to block devices and compatible cluster order; fallback behavior must split or retry at order 0.
- Swapoff `try_to_unuse()` can be CPU-intensive and intentionally retries while entries reappear under pressure.

## Test/Build Signals

Coverage should include swapon/swapoff for block devices and regular files, SSD and rotational devices, discard-once/discard-pages modes, zswap, memcg accounting, hibernation, THP swap, procfs, and migration swap entries. Runtime signals include correct `/proc/swaps` output and poll events, stable `nr_swap_pages`/`total_swap_pages`, successful swapoff with no leaked cluster tables, no lockdep failures around cluster/device locks, correct swap count overflow handling, and data-correct swapin after discard/reclaim pressure.
