# Research: sources/linux/lib/plist.c

## Purpose
`plist.c` implements non-inline operations for priority-sorted double-linked lists where lower numeric priorities are ordered before higher ones and equal-priority nodes keep FIFO-style ordering.

## Important APIs/Data Structures
- `struct plist_head` owns `node_list`.
- `struct plist_node` participates in both `node_list` and `prio_list`.
- Public operations are `plist_add()`, `plist_del()`, and `plist_requeue()`.
- Under `CONFIG_DEBUG_PLIST`, checker and self-test helpers validate list invariants.

## Control Flow
Add checks list invariants, finds the insertion point by scanning from both priority-list ends, links into `prio_list` only when the node is the first entry for its priority, and inserts into `node_list`. Delete promotes the next same-priority node into `prio_list` when deleting the representative, then removes the node from both lists. Requeue removes a node and reinserts it after other same-priority entries.

## Dependencies
The file depends on `linux/plist.h`, list helpers, bug/warn infrastructure, and optional init/module/scheduler clock support for debug tests.

## Integration Points
Priority lists are used by scheduler, locking, and wait-queue style code that needs ordered wakeups or priority inheritance metadata without embedding large inline functions everywhere.

## Risks
Callers must initialize nodes and avoid adding a non-empty node. Corrupt list links are fatal to ordering and traversal; debug checks catch some cases only when enabled. `plist_requeue()` assumes the node is already linked and the head is not empty.

## Test/Build Signals
`CONFIG_DEBUG_PLIST` enables randomized add/delete/requeue checks and a worst-case add timing loop at init. Normal build coverage should verify exported operations and plist header compatibility.

