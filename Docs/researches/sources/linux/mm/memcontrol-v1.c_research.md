# Research: sources/linux/mm/memcontrol-v1.c

## Purpose

`memcontrol-v1.c` implements legacy cgroup v1 memory-controller behavior that is not shared with the default cgroup v2 hierarchy. It supplies soft-limit reclaim bookkeeping, memory and memory+swap threshold eventfd notifications, legacy `cgroup.event_control`, cgroup v1 OOM notification/wait semantics, limit and counter file handlers, v1 stats formatting, NUMA stats, legacy kmem/TCP accounting, and initialization of per-node soft-limit trees. The file is compatibility-oriented; many user-facing files emit deprecation warnings or intentionally no-op while preserving the old ABI.

## Important APIs/Data Structures

- `struct mem_cgroup_tree_per_node` and `struct mem_cgroup_tree`: per-NUMA-node red-black trees keyed by soft-limit excess, with `rb_rightmost` caching the largest offender.
- `soft_limit_tree`: global v1 soft-limit reclaim index.
- `struct mem_cgroup_eventfd_list`: OOM eventfd entries on `memcg->oom_notify`.
- `struct mem_cgroup_event`: legacy `cgroup.event_control` registration object tying an eventfd, control file, callbacks, poll waitqueue entry, and async removal work.
- `MEMFILE_PRIVATE()`, `MEMFILE_TYPE()`, `MEMFILE_ATTR()`, and resource enums encode cgroup file private values for memory, memory+swap, kmem, and TCP counters.
- Soft-limit APIs: `memcg1_update_tree()`, `memcg1_remove_from_trees()`, `memcg1_soft_limit_reclaim()`, and helper `mem_cgroup_soft_reclaim()`.
- Charge/swap hooks: `memcg1_commit_charge()`, `memcg1_swapout()`, `memcg1_swapin()`, and `memcg1_uncharge_batch()`.
- Event APIs: threshold register/unregister helpers, `memcg_write_event_control()`, `memcg1_memcg_init()`, and `memcg1_css_offline()`.
- OOM APIs: `mem_cgroup_oom_synchronize()`, `memcg1_oom_prepare()`, `memcg1_oom_finish()`, and `memcg1_oom_recover()`.
- File tables: `mem_cgroup_legacy_files[]` and `memsw_files[]`.
- Stats/accounting APIs: `memcg1_stat_format()`, `reparent_memcg1_state_local()`, `reparent_memcg1_lruvec_state_local()`, `memcg1_account_kmem()`, `memcg1_charge_skmem()`, `memcg1_alloc_events()`, and `memcg1_free_events()`.

## Control Flow

Soft-limit maintenance starts when charge/uncharge paths call `memcg1_commit_charge()` or `memcg1_uncharge_batch()`. These update page-in/page-out events and per-CPU page-event counters with interrupts disabled, then `memcg1_check_events()` rate-limits threshold checks every 128 page events and soft-limit tree updates every 1024 page events. `memcg1_update_tree()` walks the charged memcg and ancestors, calculates `soft_limit_excess()`, and updates each node's rb-tree entry. Reclaim calls `memcg1_soft_limit_reclaim()`, picks the rightmost excessive node, reclaims with `mem_cgroup_soft_reclaim()`, reinserts the node according to its new excess, and bounds retry loops.

Threshold notification registration flows through `memcg_write_event_control()`. It parses `<event_fd> <control_fd> <args>`, validates file descriptors and cgroup ownership, maps legacy control-file names to callback pairs, registers the event, polls the eventfd for close detection, and links the event into `memcg->event_list`. Usage threshold callbacks allocate and sort RCU-protected threshold arrays; unregister swaps to a spare array and waits for RCU readers. Eventfd close schedules `memcg_event_remove()` from a waitqueue callback; cgroup offline schedules removal for all remaining events.

OOM handling is split between charge context and page-fault completion. `memcg1_oom_prepare()` marks the memcg under OOM, tries to lock the subtree with `mem_cgroup_oom_trylock()`, notifies registered eventfds, and either permits kernel OOM handling or records `current->memcg_in_oom` when userspace OOM handling is enabled during a user fault. `mem_cgroup_oom_synchronize()` later waits on `memcg_oom_waitq`, marks/unmarks OOM state, and cleans up the task's css reference. `memcg1_oom_recover()` wakes related waiters when limits are raised or OOM kill disable is cleared.

Limit writes enter `mem_cgroup_write()`. Memory and memsw limits call `mem_cgroup_resize_max()`, which preserves the invariant `memory.max <= memsw.max`, drains stock once, and attempts reclaim before returning `-EBUSY`. Soft limits are deprecated and unsupported on PREEMPT_RT. Kmem limit writes are no-ops with warnings; TCP limit writes activate socket accounting via `memcg_update_tcp_max()`. Reset writes clear watermarks or fail counts.

Stats output uses `memcg1_stat_format()` to flush stats, print local page states/events, LRU bytes, hierarchical memory/memsw limits, and total hierarchical stats. Optional NUMA output prints local and hierarchical LRU totals per node. `memcg1_init()` allocates the per-node soft-limit rb-tree containers during `subsys_initcall`.

## Dependencies

The file includes `<linux/memcontrol.h>`, swap, pagewalk, backing device, swap cgroup, eventfd, poll, sort, file, and seq buffer headers, plus local `"internal.h"`, `"swap.h"`, and `"memcontrol-v1.h"`. It calls shared memcg/page-counter infrastructure, cgroup core helpers, rb-tree primitives, eventfd and VFS polling APIs, RCU, workqueues, waitqueues, vmpressure registration, reclaim helpers, swap cgroup recording, LRU generation hooks, per-CPU allocation, and static branches for socket accounting.

## Integration Points

- The main memcg implementation calls v1 hooks declared in `memcontrol-v1.h` for charge commit, uncharge, swapout/swapin, OOM preparation/finish, css offline, stat formatting, and kmem/socket accounting.
- `mem_cgroup_legacy_files[]` defines the legacy memory cgroup file ABI, including `usage_in_bytes`, `limit_in_bytes`, `soft_limit_in_bytes`, `stat`, `force_empty`, `use_hierarchy`, `cgroup.event_control`, `swappiness`, `move_charge_at_immigrate`, `oom_control`, `pressure_level`, NUMA stats, and kmem/TCP files.
- `memsw_files[]` provides the memory+swap cgroup v1 files when memsw accounting is active.
- Swap paths integrate with `swap_cgroup_record()` and `mem_cgroup_uncharge_swap()` to transfer or remove cgroup v1 memory+swap charges.
- OOM event delivery integrates with legacy userspace OOM handlers through eventfd and `memory.oom_control`.
- Soft-limit reclaim integrates with reclaim through `memcg1_soft_limit_reclaim()` and is disabled when LRU generation handles soft reclaim or for higher-order allocations.

## Risks

- Much of the file preserves deprecated ABI behavior; removing warnings, no-ops, or odd compatibility paths can break old userspace even when behavior looks obsolete.
- The event-control path combines fd lifetime, cgroup css references, waitqueue callbacks, workqueue cleanup, RCU threshold arrays, and spinlocks; ordering bugs can produce leaks, use-after-free, or missed notifications.
- Soft-limit reclaim is best effort and intentionally race-tolerant. Changes to rb-tree locking, rightmost caching, or css reference acquisition can affect reclaim fairness and safety.
- `mem_cgroup_resize_max()` must preserve memory/memsw limit invariants under `memcg_max_mutex`; relaxing this can create impossible accounting states.
- PREEMPT_RT explicitly disables threshold/soft-limit event paths; new logic must maintain those exclusions.
- Swapout handles offlined memcgs by charging the closest online ancestor and carefully transferring memsw counters. Incorrect charge transfer can double-count or leak swap charges.
- OOM handling has split context requirements because charge paths can hold filesystem/mm locks; blocking in the wrong phase can deadlock page faults.

## Test/Build Signals

- Build coverage depends on `CONFIG_MEMCG_V1`, `CONFIG_MMU`, `CONFIG_PREEMPT_RT`, `CONFIG_NUMA`, `CONFIG_SWAP`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_DEBUG_VM`, and `CONFIG_SLUB_DEBUG`.
- In-file runtime signals include deprecation `pr_warn_once()` messages for move-charge, non-hierarchical mode, soft limits, oom_control, pressure_level, kmem limits, and TCP limits.
- Functional validation should exercise legacy cgroup v1 files, threshold eventfd notification, eventfd close cleanup, cgroup removal cleanup, OOM wait/recover behavior, memory and memsw limit resizing, force-empty reclaim, swapout/swapin accounting, NUMA stat output, and socket memory charging.
- There is no standalone test harness in this file; practical signals come from kernel build success across the relevant configs and cgroup v1 runtime tests that observe file ABI behavior and counter consistency.
