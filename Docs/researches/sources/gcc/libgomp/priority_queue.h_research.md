# Research: sources/gcc/libgomp/priority_queue.h

## Purpose
This header defines libgomp's task priority-queue data model and most of the queue manipulation logic as inline functions. It is the core scheduling container used to store team, child, and taskgroup queues while optimizing for the common single-priority case.

## Important APIs/Data Structures
- `struct priority_node`: intrusive doubly-linked-list node embedded in `struct gomp_task`.
- `struct priority_list`: one priority bucket containing a circular task list plus `last_parent_depends_on` to preserve child-queue ordering constraints.
- `struct priority_queue`: top-level queue that is either a simple `priority_list` for priority `0` or a `prio_splay_tree_s` of `priority_list` buckets when multiple priorities appear.
- Enums:
  - `priority_insert_type`: begin/end insertion policy.
  - `priority_queue_type`: distinguishes team, children, and taskgroup queues.
- Key inline APIs:
  - `priority_queue_init`, `priority_queue_empty_p`, `priority_queue_lookup_priority`
  - `priority_queue_insert`, `priority_queue_next_task`, `priority_queue_remove`
  - lower-level helpers `priority_list_insert`, `priority_tree_insert`, `priority_list_remove`
- It also instantiates the prefixed `prio_*` splay-tree declarations for priority buckets.

## Control Flow
- `priority_queue_init` prepares an empty queue with no tree root and no linked-list head.
- `priority_queue_empty_p` chooses the correct empty check depending on whether the queue is list-backed or tree-backed and optionally uses acquire semantics so taskwait-style readers observe child-task writes before seeing the queue emptied.
- `priority_queue_lookup_priority` searches only the tree representation; the list fast path implicitly represents priority `0`.
- `priority_list_insert` inserts into a circular list and, for child queues, optionally positions `parent_depends_on` tasks ahead of ordinary waiting tasks using `last_parent_depends_on`.
- `priority_tree_insert` lazily migrates any existing priority-0 list into the tree when a nonzero priority first appears, creates buckets on demand, then delegates to `priority_list_insert`.
- `priority_queue_insert` selects the list or tree path, keeping priority-0-only queues off the tree for speed.
- `priority_queue_next_task` returns the best next task. If multiple priorities exist it delegates to the out-of-line tree search; otherwise it simply returns the head of queue 1.
- `priority_list_remove` updates the circular list and uses a release store when clearing the last entry so other threads can safely observe task completion ordering.
- `priority_queue_remove` removes from the tree or list variant and propagates the release barrier when the whole queue becomes empty.

## Dependencies
- Requires `struct gomp_task` and memory-model constants from `libgomp.h`.
- Depends on `splay-tree.h` for the `prio_*` tree declaration layer.
- Expects helper functions `priority_queue_offset`, `priority_node_to_task`, and `task_to_priority_node` to map intrusive queue nodes back to tasks.

## Integration Points
- Included by libgomp task scheduling code that manipulates `gomp_team`, parent-child task queues, and taskgroup queues.
- Works with the out-of-line helpers in `priority_queue.c`, which assume the exact key layout and memory-ordering behavior defined here.
- Encodes synchronization contracts with other runtime code via acquire/release atomic operations around empty-queue transitions.

## Risks
- The intrusive design depends on exact offset calculations for each `priority_queue_type`; a layout mismatch in `struct gomp_task` would corrupt queues.
- The special handling of `last_parent_depends_on` is easy to misuse and directly affects task dependency ordering.
- Migrating from list mode to tree mode is one-way within the queue lifetime; logic that assumes `head->l` is authoritative after multiple priorities appear would be wrong.
- Memory ordering is subtle: the release store on the last removal is tied to taskwait correctness, not just data-structure cleanup.

## Test/Build Signals
- Heavy use of `static inline` means build errors surface quickly if task fields or memmodel enums change.
- `_LIBGOMP_CHECKING_` callers can layer additional verification from `priority_queue.c`.
- No standalone tests are embedded here; main signals are successful compilation, scheduler correctness, and taskwait memory-order behavior under concurrent execution.
