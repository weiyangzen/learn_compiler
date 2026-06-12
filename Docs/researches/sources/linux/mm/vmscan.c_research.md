# Research: sources/linux/mm/vmscan.c

## Purpose

`vmscan.c` is the Linux memory reclaim engine. It decides which folios to scan, age, evict, demote, write back, or preserve when memory pressure arrives from page allocation, memory cgroup limits, kswapd background balancing, hibernation, NUMA node reclaim, or explicit user-triggered reclaim. It contains both the traditional active/inactive LRU scanner and the multigenerational LRU implementation selected by `CONFIG_LRU_GEN`.

The file coordinates LRU folio isolation, reference checks, unmapping, swap allocation, dirty/writeback handling, slab shrinking, memcg protection, node watermarks, kswapd wake/sleep policy, reclaim throttling, NUMA demotion, debugfs/sysfs controls for MGLRU, and sysctl/user interfaces such as `vm.swappiness`, `zone_reclaim_mode`, and proactive reclaim.

## Important APIs and Data Structures

`struct scan_control` is the central per-reclaim invocation state. It carries the reclaim goal, target memcg, nodemask, swappiness override, GFP mask, allocation order, priority, reclaimable zone index, permissions such as `may_writepage`, `may_unmap`, and `may_swap`, MGLRU/demotion/proactive flags, memory.low retry state, compaction state, cumulative scanned/reclaimed counters, writeback/dirty accounting, and a `struct reclaim_state` for reclaim outside the LRU path.

The main public or externally visible reclaim entry points are `try_to_free_pages()`, `try_to_free_mem_cgroup_pages()`, `mem_cgroup_shrink_node()`, `reclaim_pages()`, `reclaim_clean_pages_from_list()`, `shrink_all_memory()`, `node_reclaim()`, `user_proactive_reclaim()`, `wakeup_kswapd()`, `kswapd_run()`, `kswapd_stop()`, `kswapd_clear_hopeless()`, `kswapd_try_clear_hopeless()`, `kswapd_test_hopeless()`, `drop_slab()`, `remove_mapping()`, `folio_putback_lru()`, `folio_isolate_lru()`, and `check_move_unevictable_folios()`.

Traditional LRU helpers include `get_scan_count()`, `shrink_lruvec()`, `shrink_list()`, `shrink_active_list()`, `shrink_inactive_list()`, `isolate_lru_folios()`, `move_folios_to_lru()`, and `shrink_folio_list()`. These operate on `struct lruvec`, `enum lru_list`, per-zone LRU counters, and `struct reclaim_stat`.

Folio eviction is centered on `shrink_folio_list()`. It handles locking, evictability checks, writeback state, reference classification via `folio_check_references()`, demotion via `demote_folio_list()`, swap allocation, `try_to_unmap()`, dirty pageout through `pageout()`/`writeout()`, buffer release, mapping removal through `__remove_mapping()`, memcg uncharge, and batched freeing.

MGLRU state uses `struct lru_gen_folio`, `struct lru_gen_mm_state`, `struct lru_gen_mm_walk`, memcg LRU buckets, generation sequence numbers, per-generation folio lists, Bloom filters, refault/evicted/protected feedback, and sysfs/debugfs file operations. Important functions include `lru_gen_age_node()`, `lru_gen_shrink_node()`, `lru_gen_shrink_lruvec()`, `try_to_inc_max_seq()`, `inc_min_seq()`, `evict_folios()`, `lru_gen_look_around()`, `lru_gen_change_state()`, and the `lru_gen_*_memcg()` lifecycle helpers.

Key tunables and interfaces are `vm_swappiness`, `node_reclaim_mode`, `sysctl_min_unmapped_ratio`, `sysctl_min_slab_ratio`, MGLRU sysfs attributes `lru_gen/enabled` and `lru_gen/min_ttl_ms`, debugfs files `lru_gen` and `lru_gen_full`, and NUMA node `reclaim` device attribute when sysfs and NUMA are enabled.

## Control Flow

Direct reclaim starts in `try_to_free_pages()`. It builds `scan_control`, optionally throttles through `throttle_direct_reclaim()`, marks the current task reclaim state, emits direct reclaim tracepoints, and calls `do_try_to_free_pages()`. `do_try_to_free_pages()` loops from high to low priority, calls `shrink_zones()`, and retries with a full memcg walk, forced deactivation, or memory.low override before declaring no progress.

`shrink_zones()` walks eligible zones in the zonelist, applies cpuset and compaction checks, performs memcg v1 soft-limit reclaim for global pressure, and calls `shrink_node()` once per pgdat. `shrink_node()` picks the MGLRU path for root reclaim when enabled, otherwise prepares scan balancing, walks memcgs with `shrink_node_memcgs()`, shrinks slab, accounts vmpressure, manages congestion/writeback throttling, and can repeat for reclaim/compaction.

Classic LRU reclaim flows through `prepare_scan_control()` and `get_scan_count()` to choose anon/file and active/inactive scan counts. `shrink_lruvec()` then scans in `SWAP_CLUSTER_MAX` batches. Active lists are deactivated by `shrink_active_list()`. Inactive lists are isolated by `isolate_lru_folios()`, reclaimed by `shrink_folio_list()`, and remaining folios are returned by `move_folios_to_lru()`.

The folio eviction flow checks lockability, poison, evictability, `may_unmap`, dirty/writeback state, reference bits, and demotion eligibility. Reclaimable anon folios may receive swap backing, mapped folios are unmapped, dirty folios may be written out, buffers are released, mappings are removed, lazyfree folios are special-cased, and successfully reclaimed folios are batched for memcg uncharge and freeing.

MGLRU reclaim replaces scan-count balancing with generation aging and eviction. Aging walks mm page tables when available, clears young bits, promotes referenced folios to the current generation, and feeds Bloom filters. Eviction selects an evictable type and tier using PID-like refault feedback, isolates cold folios from the oldest generation, reuses `shrink_folio_list()`, retries clean rejected folios, and rotates memcg lruvecs between young/old/tail positions.

Kswapd runs from `kswapd()`. It sleeps through `kswapd_try_to_sleep()` until woken by `wakeup_kswapd()`, then calls `balance_pgdat()`. `balance_pgdat()` handles watermark boost reclaim, active reclaim flags, background anon aging, memcg soft-limit reclaim, node shrinking, pfmemalloc wakeups, freezer state, failure accounting, and compaction wakeups. Hopeless nodes are tracked with `pgdat->kswapd_failures`.

NUMA node reclaim enters through `node_reclaim()`, checks reclaimable page cache/slab thresholds and node locality, serializes on `PGDAT_RECLAIM_LOCKED`, and calls `__node_reclaim()`. User proactive reclaim parses byte counts and `swappiness=` options in `user_proactive_reclaim()` and dispatches either memcg reclaim or node reclaim in batches.

## Dependencies

This file depends heavily on core MM headers and subsystems: folios, LRUs, page cache, rmap, swap, shmem, memcg, vmstat, vmpressure, writeback, compaction, pagewalk, memory tiers/demotion, sysctl, debugfs, sysfs, freezer, kthreads, PSI, delay accounting, and tracing. Local MM dependencies include `internal.h` and `swap.h`.

Important external operations include `mem_cgroup_iter()`, `mem_cgroup_lruvec()`, `mem_cgroup_protection()`, `mem_cgroup_swappiness()`, `shrink_slab()`, `try_to_unmap()`, `folio_referenced()`, `workingset_eviction()`, `swap_writeout()`, `shmem_writeout()`, `folio_alloc_swap()`, `migrate_pages()`, `next_demotion_node()`, `compaction_suitable()`, `wakeup_kcompactd()`, `wakeup_flusher_threads()`, `vmpressure()`, `walk_page_range()`, and the tracepoints from `trace/events/vmscan.h`.

Configuration gates materially change behavior. `CONFIG_MEMCG` controls cgroup reclaim and per-memcg protection. `CONFIG_LRU_GEN` enables MGLRU. `CONFIG_LRU_GEN_WALKS_MMU` enables page-table based aging. `CONFIG_CGROUP_WRITEBACK` changes writeback throttling assumptions. `CONFIG_NUMA` adds zone/node reclaim controls. `CONFIG_HIBERNATION` adds `shrink_all_memory()`. `CONFIG_SYSFS` plus `CONFIG_NUMA` adds per-node proactive reclaim.

## Integration Points

The page allocator integrates through `try_to_free_pages()`, `wakeup_kswapd()`, watermarks, reclaim/compaction checks, pfmemalloc throttling, and zone reclaim. Kswapd integrates with per-node `pgdat` state, watermarks, per-cpu vmstat thresholds, kcompactd, freezer support, and memory hotplug start/stop hooks.

Memory cgroups integrate through target memcg reclaim, `memory.low`/`memory.min` protection, cgroup v1 soft limits, memcg swappiness, memcg LRU vectors, memcg lifecycle hooks for MGLRU, memcg vmpressure events, and proactive reclaim from cgroup interfaces.

Filesystem and swap integration appears in dirty page handling, shmem/swap writeout, mapping error propagation, inode LRU updates, `mapping_shrinkable()`, DAX exclusion for shadow entries, buffer-head pressure, flusher wakeups, and swap limits. The code deliberately avoids writing ordinary filesystem file pages from reclaim, except tmpfs/shmem and swapcache paths.

Observability is provided by vmscan tracepoints, vm events, vmstat counters, PSI/delay accounting, sysctl registration in `kswapd_init()`, MGLRU sysfs/debugfs files, and exported helpers such as `check_move_unevictable_folios()`.

## Risks

Reclaim correctness is concurrency-sensitive. Folio isolation, LRU flag transitions, refcount freezing, mapping removal, memcg migration, page-table young-bit clearing, and MGLRU generation updates must preserve lock ordering and counter consistency. Small ordering mistakes can cause lost dirty data, double LRU insertion, stale counters, or use-after-free around mappings.

Forward progress depends on subtle heuristics. Bad scan balance, memcg protection retries, cache trim mode, priority changes, dirty/writeback throttling, or kswapd hopeless-node accounting can produce premature OOMs, excessive reclaim, reclaim stalls, thrashing, or endless background reclaim.

Dirty/writeback handling is particularly fragile. The code distinguishes global reclaim, cgroup reclaim, cgroup v1 writeback behavior, GFP_NOFS/GFP_NOIO contexts, mapping deadlock risks, and kswapd writeback stalls. Regressions here can deadlock reclaim or cause severe latency.

MGLRU has additional risks from generation sequence invariants, Bloom filter aging feedback, page-table walker races, memcg reparenting, and runtime switching between classic LRU and MGLRU. Its debugfs command path is powerful and depends on strict parsing and reclaim-state setup.

NUMA demotion and node reclaim can change reclaim semantics. Demotion may count as reclaimed progress but preserve memory contents on lower tiers, while node reclaim may delay allocations for locality and must avoid remote CPU nodes unless allowed.

## Test and Build Signals

Build coverage should include configurations with and without `CONFIG_MEMCG`, `CONFIG_LRU_GEN`, `CONFIG_LRU_GEN_WALKS_MMU`, `CONFIG_NUMA`, `CONFIG_CGROUP_WRITEBACK`, and `CONFIG_HIBERNATION`. Compile-time assertions in this file check scan-control field ranges, MGLRU generation width, and VM event counter layout assumptions.

Runtime smoke signals include successful boot, kswapd thread creation per memory node, `/proc/sys/vm/swappiness` registration, optional `/proc/sys/vm/zone_reclaim_mode`, MGLRU sysfs/debugfs file creation, and absence of `VM_WARN_ON_ONCE`, `BUG_ON`, lockdep, or list corruption reports under memory pressure.

Functional tests should exercise direct reclaim under allocation pressure, memcg limit and proactive reclaim, memory.low/min protection behavior, swap/no-swap cases, dirty writeback pressure, shmem swapout, high-order allocation reclaim/compaction, NUMA demotion, node reclaim, hibernation reclaim when enabled, and MGLRU enable/disable plus debugfs aging/eviction commands.

Useful observability signals are vmscan tracepoints, `PGSCAN_*`, `PGSTEAL_*`, `PGDEMOTE_*`, `PGACTIVATE`, `PGDEACTIVATE`, `ALLOCSTALL`, `PAGEOUTRUN`, `KSWAPD_*`, vmpressure events, PSI memory stalls, kswapd failure traces, and debugfs `lru_gen` generation movement.
