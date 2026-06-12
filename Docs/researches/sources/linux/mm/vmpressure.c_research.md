# Research: sources/linux/mm/vmpressure.c

## Purpose

`vmpressure.c` implements memory-pressure accounting and notification for memory cgroups. It turns reclaim observations into coarse pressure levels, signals registered userspace eventfds in hierarchy-aware modes, and informs in-kernel consumers when non-root cgroups experience inefficient reclaim.

The file is centered on two input signals from reclaim:

- scanned/reclaimed page counts, which estimate reclaim efficiency over a window;
- reclaim priority, which can force a critical event when the scanner reaches deep priority levels before enough pages accumulate in the window.

## Important APIs and Data Structures

Externally used functions:

- `vmpressure()` records pressure from reclaim activity. In legacy tree mode it accumulates subtree pressure and schedules notification work. In non-tree mode it updates in-kernel pressure state for eligible non-root cgroups.
- `vmpressure_prio()` converts low reclaim priority into a critical tree-mode pressure event.
- `vmpressure_register_event()` parses an event specification and registers an `eventfd_ctx` against a memcg's `struct vmpressure`.
- `vmpressure_unregister_event()` removes one eventfd registration.
- `vmpressure_init()` initializes locks, event list, and work item in a `struct vmpressure`.
- `vmpressure_cleanup()` flushes pending work before the embedding object is destroyed.

Internal constants and thresholds:

- `vmpressure_win` is the scanned-page window used for averaging and low-event rate limiting. It is `SWAP_CLUSTER_MAX * 16`.
- `vmpressure_level_med` is `60`, and `vmpressure_level_critical` is `95`; these are percentage thresholds for reclaim pressure.
- `vmpressure_level_critical_prio` is derived from `ilog2(100 / 10)` and marks reclaim priority deep enough to report critical pressure.

Internal enums and tables:

- `enum vmpressure_levels` defines `low`, `medium`, and `critical`.
- `enum vmpressure_modes` defines default/no-passthrough, hierarchy, and local modes.
- `vmpressure_str_levels[]` and `vmpressure_str_modes[]` map cgroup event arguments to those enums.

Primary event structure:

- `struct vmpressure_event` contains the registered `eventfd_ctx`, pressure threshold, propagation mode, and list node.

The file also relies on fields in `struct vmpressure` that are defined elsewhere: `sr_lock`, `events_lock`, `events`, `work`, `scanned`, `reclaimed`, `tree_scanned`, and `tree_reclaimed`.

## Control Flow

`vmpressure()` first exits when memory cgroups are disabled. It then filters unsupported reporting modes: on non-default cgroup hierarchy, non-tree in-kernel reporting is skipped. It also filters GFP masks that represent pressure userspace cannot usefully relieve; only highmem, movable, IO, FS, and normal indirect reclaim-style masks are counted. A zero scanned count is ignored because priority-based notification handles the critical case.

In tree mode, `vmpressure()` accumulates `scanned` and `reclaimed` into `tree_scanned` and `tree_reclaimed` under `sr_lock`. If accumulated scanned pages are still below `vmpressure_win`, it returns. Once the window is reached, it schedules `vmpressure_work_fn()`.

`vmpressure_work_fn()` drains the tree counters under `sr_lock`, computes a level with `vmpressure_calc_level()`, then walks from the current memcg's `vmpressure` object to each parent using `vmpressure_parent()`. At each level it calls `vmpressure_event()`. The `ancestor` flag becomes true after the originating cgroup, and `signalled` becomes true once any lower level delivered an event.

`vmpressure_event()` iterates registered events under `events_lock`. It skips local-only events when notifying an ancestor, skips default/no-passthrough events after a lower cgroup has already been signalled, and skips events whose configured threshold is higher than the current level. Matching events receive `eventfd_signal()`.

In non-tree mode, `vmpressure()` accumulates `scanned` and `reclaimed` in the local counters. Once the window is reached, it computes the level synchronously. For levels above low, it calls `mem_cgroup_set_socket_pressure(memcg)`, allowing socket buffer allocation logic to react to LRU reclaim pressure.

`vmpressure_prio()` reports critical pressure by calling `vmpressure()` with `scanned = vmpressure_win` and `reclaimed = 0` when reclaim priority is at or below the configured critical-priority threshold.

Event registration parses a comma-delimited `args` string. The first token must match `low`, `medium`, or `critical`; the optional second token must match `default`, `hierarchy`, or `local`. A `vmpressure_event` is allocated, initialized, and appended to the memcg's event list. Unregistration scans for the matching eventfd, unlinks it, and frees the event object.

## Dependencies

This file depends on:

- memory cgroup helpers: `mem_cgroup_disabled()`, `memcg_to_vmpressure()`, `vmpressure_to_memcg()`, `parent_mem_cgroup()`, `mem_cgroup_is_root()`, and `mem_cgroup_set_socket_pressure()`;
- cgroup hierarchy detection through `cgroup_subsys_on_dfl(memory_cgrp_subsys)`;
- reclaim constants and GFP bits from swap/mm headers;
- eventfd signaling for userspace notification;
- workqueues, spinlocks, mutexes, and linked lists for deferred event delivery and synchronization;
- string parsing and matching helpers such as `kstrndup()`, `strsep()`, and `match_string()`;
- allocation helpers such as `kzalloc_obj()` and `kfree()`.

## Integration Points

The main producer is the reclaim/vmscan path, which calls `vmpressure()` with reclaim accounting and `vmpressure_prio()` as priority changes. The primary data owner is the memory cgroup subsystem, which embeds `struct vmpressure`, initializes it with `vmpressure_init()`, exposes registration as a memcg event method, and calls cleanup before destruction.

Userspace integration happens through memcg eventfd registrations. Event modes control propagation across the cgroup hierarchy:

- default/no-passthrough events notify at their level unless a child has already been signalled;
- hierarchy events can receive ancestor notifications even after child notification;
- local events receive only local pressure events.

In-kernel integration currently sets socket pressure for non-root cgroups when reclaim efficiency reaches medium or critical levels in non-tree mode.

## Risks

Thresholds are empirical and intentionally coarse. `vmpressure_win` controls both averaging and notification latency, so changing it can produce false positives when too small or delayed pressure reporting when too large.

The scanned/reclaimed ratio can mislead when reclaimed exceeds scanned, such as slab reclaim without matching scanned LRU pages. The code treats that as low pressure by leaving pressure at zero.

Event propagation is subtle. The combination of `ancestor`, `signalled`, and event mode decides whether parent cgroups receive notifications. A change here can alter userspace-visible cgroup semantics.

The GFP filter avoids reporting pressure that userspace cannot fix, such as DMA-only pressure. Over-broadening the filter would cause noisy events; over-tightening it would hide real reclaim pressure.

Workqueue delivery batches tree-mode notifications and resets counters. Concurrent callers can reschedule work before previous work drains counters, so the worker explicitly handles a zero-scanned case.

`vmpressure_cleanup()` only flushes work; event list ownership and unregister ordering must still be managed by the embedding memcg lifecycle.

## Test and Build Signals

Build coverage should include memory cgroup support, eventfd support, and both default and non-default cgroup hierarchy behavior. The file has no local self-test hooks, so signals come from memcg event registration paths, reclaim-driven events, and callers observing socket pressure state.

Runtime validation points include:

- registering valid `low`, `medium`, and `critical` events with optional `default`, `hierarchy`, and `local` modes;
- rejecting invalid event argument strings with `-EINVAL`;
- delivering eventfd notifications once scanned pages cross `vmpressure_win`;
- propagating events to ancestors according to mode;
- producing critical events through `vmpressure_prio()` at deep reclaim priority;
- ensuring non-tree/default-hierarchy paths set socket pressure only for non-root memcgs and only above low pressure.
