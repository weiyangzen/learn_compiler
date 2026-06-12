# Research: sources/linux/mm/memcontrol.c

## Purpose

`memcontrol.c` implements the Linux memory cgroup controller. It owns the default-hierarchy `memory` controller registration, memory and swap limit enforcement, per-memcg statistics, folio charging and uncharging, kernel object accounting, socket memory accounting, cgroupfs control files, memory pressure reporting, OOM integration, and optional swap/zswap interfaces.

The file is intentionally central: page-cache, anonymous memory, shmem, hugetlb, slab, socket, writeback, reclaim, OOM, swap, zswap, and cgroup lifecycle paths all depend on it to attribute memory to a `struct mem_cgroup` and enforce configured policy.

## Important APIs/Data Structures

- Global controller objects:
  - `memory_cgrp_subsys`: cgroup subsystem descriptor with lifecycle hooks, attach/fork/exit hooks, rstat flushing, and cgroupfs file tables.
  - `root_mem_cgroup`: root memory cgroup pointer.
  - `int_active_memcg`: per-CPU active memcg used outside normal task context.
  - `memcg_kmem_online_key`, `memcg_bpf_enabled_key`, `memcg_sockets_enabled_key`: static keys controlling fast paths.
- Core public helpers:
  - `get_mem_cgroup_from_mm()`, `get_mem_cgroup_from_current()`, `get_mem_cgroup_from_folio()`, `mem_cgroup_from_task()`.
  - `__mem_cgroup_charge()`, `mem_cgroup_swapin_charge_folio()`, `mem_cgroup_charge_hugetlb()`.
  - `__mem_cgroup_uncharge()`, `__mem_cgroup_uncharge_folios()`, `mem_cgroup_replace_folio()`, `mem_cgroup_migrate()`.
  - `mod_memcg_state()`, `mod_lruvec_state()`, `lruvec_stat_mod_folio()`, `count_memcg_events()`.
  - `mem_cgroup_iter()`, `mem_cgroup_iter_break()`, `mem_cgroup_scan_tasks()`.
  - `mem_cgroup_sk_alloc()`, `mem_cgroup_sk_charge()`, `mem_cgroup_sk_uncharge()`.
- Important internal structures:
  - `struct memcg_vmstats_percpu` and `struct memcg_vmstats`: per-CPU and aggregate stats/events, with pending propagation through cgroup rstat.
  - `struct lruvec_stats_percpu` and `struct lruvec_stats`: node/lruvec-local stats.
  - `struct memcg_stock_pcp`: per-CPU cached page charges for common allocation/uncharge batching.
  - `struct obj_stock_pcp`: per-CPU cached kernel object charges and slab vmstat deltas.
  - `struct obj_cgroup`: object accounting anchor for slab/kernel memory ownership.
  - `struct uncharge_gather`: batches uncharge work by `obj_cgroup`.
  - `struct aggregate_control`: generic rstat aggregation cursor.
- User-visible cgroupfs file tables:
  - `memory_files`: `memory.current`, `peak`, `min`, `low`, `high`, `max`, `events`, `events.local`, `stat`, optional `numa_stat`, `oom.group`, `reclaim`.
  - `swap_files`: `memory.swap.current`, `high`, `max`, `peak`, `events`.
  - `zswap_files`: `memory.zswap.current`, `max`, `writeback`.

## Control Flow

- Initialization starts in `mem_cgroup_init()` before normal cgroup setup. It registers CPU-hotplug cleanup, allocates the `memcg` workqueue, initializes per-CPU stock drain work, and creates caches for `struct mem_cgroup` and `struct mem_cgroup_per_node`.
- Cgroup creation flows through `mem_cgroup_css_alloc()`:
  - Allocates `struct mem_cgroup`, vmstats, percpu stats, per-node `lruvec` data, writeback domain, and v1 event state.
  - Initializes page counters and inherited tunables.
  - For the root, initializes stat/event index maps and publishes `root_mem_cgroup`.
- Cgroup online/offline:
  - `mem_cgroup_css_online()` enables kmem accounting, allocates shrinker info, creates per-node `obj_cgroup`s, starts periodic stats flush for root, onlines LRU generation support, and publishes the private memcg ID.
  - `mem_cgroup_css_offline()` resets protections, cleans zswap state, reparents kmem/list-lru/deferred split state, offlines writeback and LRU generation, drains per-CPU stocks, and releases the private ID reference.
  - `mem_cgroup_css_free()` tears down static-key users, vmpressure, pending work, v1 state, shrinker info, writeback domain, per-node state, and vmstats.
- Charging:
  - `__mem_cgroup_charge()` obtains the target memcg from an `mm_struct`, then calls `charge_memcg()`.
  - `charge_memcg()` gets an `obj_cgroup`, uses `try_charge_memcg()` for non-root accounting, commits ownership into `folio->memcg_data`, and calls v1 charge accounting.
  - `try_charge_memcg()` first consumes per-CPU stock, then tries page counters, then reclaims, drains stocks, retries, invokes memcg OOM if needed, or force-charges for privileged/no-fail cases. Successful charges also schedule or perform `memory.high` and `swap.high` reclaim/throttling work.
- Uncharging:
  - `__mem_cgroup_uncharge()` and `__mem_cgroup_uncharge_folios()` gather by `obj_cgroup`, clear folio memcg data, uncharge page counters, update kmem/v1 state, and drop object references.
  - Replacement/migration helpers preserve or transfer charges when folios move.
- Stats:
  - Fast paths update per-CPU stats through `__mod_memcg_state()` and `__mod_memcg_lruvec_state()`.
  - `memcg_rstat_updated()` propagates update pressure upward.
  - `mem_cgroup_css_rstat_flush()` folds per-CPU state/events and lruvec stats into aggregate and local arrays.
  - `memory_stat_show()` and NUMA/stat helpers flush as needed and format user-visible output.
- Limit control:
  - `memory_min_write()`, `memory_low_write()`, `memory_high_write()`, and `memory_max_write()` parse cgroupfs input and update page counters.
  - `memory.high` and `memory.max` writes may reclaim synchronously unless opened with `O_NONBLOCK`; `memory.max` may invoke memcg OOM.
- OOM:
  - `mem_cgroup_oom()` emits events, coordinates cgroup v1 OOM state, and calls `out_of_memory()` under `oom_lock`.
  - `mem_cgroup_get_oom_group()` walks from victim cgroup to the OOM domain to honor `memory.oom.group`.
- Kernel object/slab accounting:
  - Tasks lazily update `task->objcg` through fork/attach hooks and `current_objcg_update()`.
  - Slab allocation/free hooks charge `obj_cgroup`s, attach object extensions, and cache charge remainders in `obj_stock_pcp`.
- Swap/zswap:
  - `__mem_cgroup_try_charge_swap()` records swap ownership with private memcg IDs.
  - `mem_cgroup_swapin_charge_folio()` reuses swap ownership on swapin or falls back to the faulting `mm`.
  - zswap helpers enforce zswap limits and charge compressed backend memory.

## Dependencies

- Cgroup core: CSS lifecycle, cgroupfs file registration, task migration, cgroup IDs, rstat.
- MM core: folios, LRU vectors, reclaim, page counters, swap, shmem, hugetlb, page migration, deferred split queues.
- Slab/object accounting: slab object extensions, `kmem_cache`, list_lru, per-object metadata.
- VM statistics/events: node stats, vm events, tracepoints, rstat, per-CPU counters.
- OOM and pressure: `oom_lock`, `out_of_memory()`, PSI, vmpressure.
- Writeback: optional cgroup writeback domains and foreign dirty tracking.
- Networking: socket memory association and charging.
- Optional compile-time features: `CONFIG_MEMCG_V1`, `CONFIG_SWAP`, `CONFIG_ZSWAP`, `CONFIG_CGROUP_WRITEBACK`, `CONFIG_HUGETLB_PAGE`, `CONFIG_NUMA`, `CONFIG_LRU_GEN`, `CONFIG_MEMCG_NMI_*`, `CONFIG_TRANSPARENT_HUGEPAGE`.

## Integration Points

- Page allocation and fault paths call `__mem_cgroup_charge()` before inserting folios into managed state.
- Swap paths use `__mem_cgroup_try_charge_swap()`, `__mem_cgroup_uncharge_swap()`, and `mem_cgroup_swapin_charge_folio()`.
- Shmem/memfd restore code can call `mem_cgroup_charge()` before adding restored folios to a mapping.
- Slab allocator hooks call `__memcg_slab_post_alloc_hook()` and `__memcg_slab_free_hook()`.
- Socket code calls `mem_cgroup_sk_alloc()`, `mem_cgroup_sk_inherit()`, and charge/uncharge helpers.
- Reclaim uses `mem_cgroup_iter()` to distribute hierarchy walks and `mem_cgroup_calculate_protection()` to compute `memory.min`/`memory.low` effects.
- Writeback consults `mem_cgroup_wb_domain()`, `mem_cgroup_wb_stats()`, and foreign dirty flush tracking.
- Userspace integrates through cgroupfs files declared in `memory_files`, `swap_files`, and `zswap_files`.

## Risks

- Reference lifetimes are delicate: CSS refs, private memcg ID refs, `obj_cgroup` percpu refs, and folio ownership all cross cgroup offline/free boundaries.
- `try_charge_memcg()` mixes fast-path stock accounting, reclaim, OOM, forced charges, and high-limit throttling; small changes can affect reclaim latency, OOM behavior, or accounting accuracy.
- Stats are intentionally approximate between rstat flushes. Readers needing exact values must force or tolerate delayed propagation.
- Per-CPU stocks improve performance but can hide usage until drained; limit writers and offlining paths must drain carefully.
- Reparenting order matters: list_lru/deferred split state is reparented before `obj_cgroup`s to avoid assigning state to the wrong parent.
- NMI-safe accounting has separate atomic paths under relevant configs; callers must respect those constraints.
- Private 16-bit memcg IDs can be recycled; swap and shadow-entry users must hold/release ID refs exactly.
- User-facing cgroupfs semantics are ABI-sensitive, especially output names/units in `memory.stat` and event files.
- Optional features create many build matrix edges; code hidden by one config may be central in another.

## Test/Build Signals

- Build signals:
  - Compile with representative matrices: `CONFIG_MEMCG`, `CONFIG_MEMCG_V1`, `CONFIG_SWAP`, `CONFIG_ZSWAP`, `CONFIG_CGROUP_WRITEBACK`, `CONFIG_HUGETLB_PAGE`, `CONFIG_NUMA`, and `CONFIG_LRU_GEN`.
  - Watch for `BUILD_BUG_ON()` limits around `MEMCG_CHARGE_BATCH`, stat index sizes, and per-cpu storage types.
  - Tracepoint and export users require symbol compatibility for public helpers.
- Runtime signals:
  - cgroup v2 tests for `memory.current`, `min`, `low`, `high`, `max`, `peak`, `events`, `events.local`, `stat`, `oom.group`, and `reclaim`.
  - Limit enforcement tests should cover charge success, reclaim success, `memory.high` throttling, `memory.max` OOM, `O_NONBLOCK` writes, and task death during reclaim.
  - Swap/zswap tests should validate `memory.swap.*`, swap ownership on swapout/swapin, zswap max/writeback behavior, and private ID release.
  - Slab/kmem tests should exercise object allocation/free, task migration, cgroup offline reparenting, CPU hotplug stock drain, and NMI-safe configs where enabled.
  - Writeback tests should cover dirty accounting, headroom calculation, and foreign dirty flushes under `CONFIG_CGROUP_WRITEBACK`.
