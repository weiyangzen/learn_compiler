# Research: sources/linux/block/bfq-iosched.h

## Purpose
This header is the internal contract for the BFQ block I/O scheduler. It defines the scheduler's persistent data structures, cgroup-facing state, logging helpers, and the function prototypes used by the BFQ algorithm and its surrounding queue-management code.

## Important APIs/Data Structures
- `struct bfq_service_tree` models one B-WF2Q+ service tree per I/O priority class, with separate active and idle rbtrees plus virtual-time bookkeeping.
- `struct bfq_sched_data` is the per-level scheduler state that tracks the current in-service entity, the cached next candidate, and three class-specific service trees.
- `struct bfq_entity` is the generic schedulable node used for both leaf queues and hierarchical groups; it carries timestamps, budget, weight, parent links, and pointers to its containing scheduler state.
- `struct bfq_queue` is the leaf queue abstraction for process or shared I/O streams, combining request trees, think-time history, weight-raising state, actuator routing, and the embedded `struct bfq_entity`.
- `struct bfq_group`, `struct bfq_group_data`, and `struct bfqg_stats` bridge BFQ to blk-cgroup when `CONFIG_BFQ_GROUP_IOSCHED` is enabled.
- The header declares the BFQ scheduling entry points such as `bfq_activate_bfqq()`, `bfq_deactivate_bfqq()`, `bfq_get_next_queue()`, `bfq_bfqq_served()`, and group/accounting helpers such as `bfq_bio_bfqg()` and `bfqg_stats_update_*()`.

## Control Flow
This file does not implement runtime scheduling itself; instead it defines the objects that later code mutates. A request stream is represented by a `bfq_queue`, whose embedded `bfq_entity` can be inserted into a parent `bfq_sched_data` service tree. Group scheduling adds intermediate `bfq_group` entities, so selection can walk from the root group's `sched_data` down to a leaf queue. The declared APIs expose the expected lifecycle: initialize entities, add or remove queues from busy state, update service and weights, choose the next queue, and propagate cgroup/accounting updates around that path.

## Dependencies
The header includes kernel timing and trace support through `<linux/hrtimer.h>` and `<linux/blktrace_api.h>`, and it directly depends on `blk-cgroup-rwstat.h` for BFQ's per-cgroup statistics fields. Many declarations assume block-layer core types such as `struct request_queue`, `struct request`, `struct bio`, `struct blkcg_gq`, and io-context structures that are defined elsewhere in the block subsystem.

## Integration Points
`bfq-wf2q.c` consumes the service-tree and entity definitions to implement the B-WF2Q+ scheduler. Other BFQ source files use the queue, group, and logging declarations to manage request insertion, expiration, cooperative merges, and cgroup policy attachment. The blk-cgroup hooks in this header make BFQ a policy layered on top of the generic block cgroup core rather than a standalone scheduler.

## Risks
The header is layout-critical: `struct bfq_entity` and `struct bfq_queue` are embedded and container-cast in several directions, so field-order mistakes would break runtime casts. Conditional compilation also changes structure shape and helper behavior; code must respect the `CONFIG_BFQ_GROUP_IOSCHED` and `CONFIG_BFQ_CGROUP_DEBUG` variants or it will mis-handle hierarchy and stats. The exposed macros that stop traversal at the root group are subtle and can hide lifetime bugs if callers free queues while walking parents.

## Test/Build Signals
Build signals include successful compilation in both grouped and non-grouped BFQ configurations, because this header provides alternate definitions and traversal macros for each mode. Runtime-facing signals visible from the declarations are BFQ trace messages via `bfq_log_bfqq()` / `bfq_log()`, busy-queue counters in `struct bfq_data`, and blk-cgroup statistics fields that later show up through policy reporting paths.
