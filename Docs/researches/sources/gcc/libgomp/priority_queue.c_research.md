# Research: sources/gcc/libgomp/priority_queue.c

## Purpose
This file provides the out-of-line logic for libgomp's task priority queues. It handles queue verification, predicate-based search, removal from tree-backed queues, and selection of the highest-priority runnable task.

## Important APIs/Data Structures
- `struct priority_queue`, `struct priority_list`, and `struct priority_node` are defined in the companion header and manipulated here.
- `enum priority_queue_type` selects which embedded queue node in `struct gomp_task` is being operated on.
- `priority_queue_find`: returns the highest-priority task satisfying a caller-provided predicate.
- `priority_tree_remove`: removes a node from the splay-tree-backed representation.
- `priority_tree_next_task`: compares two queues and chooses the best `GOMP_TASK_WAITING` candidate.
- Debug-only helpers under `_LIBGOMP_CHECKING_`: `priority_queue_task_in_queue_p` and `priority_queue_verify`.

## Control Flow
- In checking builds, verification starts with `priority_queue_verify`, which dispatches to either a single-list walk or a tree-wide `prio_splay_tree_foreach`.
- `priority_list_verify` enforces queue ordering invariants: waiting tasks must stay ahead of tied/running tasks, and in child queues `parent_depends_on` waiting tasks must stay ahead of ordinary waiting tasks.
- `priority_queue_find` chooses either `priority_tree_find` or `priority_list_find`. The tree walk searches right-first so higher numeric priorities are examined before lower ones.
- `priority_tree_remove` derives the task priority from the queue node, looks up the corresponding `priority_list`, removes the node, and if that list becomes empty, removes the whole priority bucket from the splay tree and frees it.
- `priority_tree_next_task_1` recursively searches for the highest-priority waiting task in a tree.
- `priority_tree_next_task` first looks in queue 1, optionally compares with queue 2, and breaks equal-priority ties using `parent_depends_on` semantics.
- The bottom of the file instantiates the generic splay-tree implementation for `priority_list` keys by defining `prio_splay_compare` and including `splay-tree.h` with `splay_tree_c`.

## Dependencies
- `libgomp.h` for task definitions, fatal-error helpers, memory allocation, and the queue-inline helpers declared in `priority_queue.h`.
- The generated `prio_*` splay-tree API, instantiated from `splay-tree.h`/`splay-tree.c`.
- `_LIBGOMP_CHECKING_` gates additional diagnostics and queue consistency checks.

## Integration Points
- Called by task scheduling and taskwait code elsewhere in libgomp through the queue API declared in `priority_queue.h`.
- Relies on `priority_node_to_task` and `priority_queue_lookup_priority` inline helpers from the header, so the out-of-line code is tightly coupled to that layout contract.
- Uses the splay-tree template to represent multi-priority queues while keeping the priority-0 fast path out of the tree.

## Risks
- The queue semantics depend on subtle ordering invariants between waiting, tied, and dependency-delayed tasks; callers that insert tasks incorrectly can violate scheduler fairness or correctness.
- `priority_tree_remove` frees empty `priority_list` buckets immediately, so stale pointers to list nodes or list headers would become dangling.
- Tree walks are recursive; depth is expected to stay reasonable because splay trees self-adjust, but pathological usage could still increase stack depth.
- Equal-priority handling assumes queue identity and `parent_depends_on` metadata are consistent across compared queues.

## Test/Build Signals
- `_LIBGOMP_CHECKING_` adds strong runtime assertions for membership and ordering.
- The splay-tree instantiation at the end is a build signal: if the comparator or key layout changes, this file will fail to compile or behave incorrectly.
- There are no local unit tests in the file; confidence comes from task-scheduling behavior, checking builds, and correct integration with libgomp task runtime paths.
