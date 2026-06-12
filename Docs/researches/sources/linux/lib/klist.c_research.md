# Research: sources/linux/lib/klist.c

## Purpose
This file implements `klist`, a reference-counted and lock-protected list abstraction that permits safe iteration while nodes are added or removed. It is designed for object lists where removal must wait for active iterators.

## Important APIs and Data Structures
- `struct klist` wraps a `list_head`, spinlock, and optional get/put callbacks for embedding objects.
- `struct klist_node` embeds a list node, owning klist pointer, and `kref`.
- `struct klist_iter` tracks iteration state.
- Public APIs include `klist_init()`, add helpers, `klist_del()`, `klist_remove()`, `klist_node_attached()`, iterator init/exit, `klist_next()`, and `klist_prev()`.
- The low bit of `n_klist` is used as `KNODE_DEAD`.

## Control Flow
Add operations initialize a node, set its klist pointer, take an optional owner reference, and splice it under the klist lock. Deletion marks the node dead and drops its kref; actual list removal occurs only when the reference reaches zero. `klist_remove()` installs a waiter, calls delete, and sleeps until `klist_release()` wakes it after final removal. Iterators lock the list, drop the previous node reference, skip dead nodes, take a reference on the next or previous live node, and then unlock.

## Dependencies
The file depends on `<linux/klist.h>`, `<linux/export.h>`, scheduler sleep/wake APIs, spinlocks, krefs, and list primitives.

## Integration Points
Driver core style object collections can embed `klist_node` in refcounted objects and provide get/put callbacks so iteration safely holds object references. Removal paths use `klist_remove()` when they must block until all iterators are done.

## Risks
The dead-bit encoding assumes the klist pointer has an unused low bit due to alignment. Callers must call `klist_iter_exit()` if they stop early or references can leak. `klist_remove()` sleeps uninterruptibly and must not be used in atomic context. Mispaired get/put callbacks can leak or prematurely free embedding objects.

## Test/Build Signals
There are no local tests. Runtime validation is indirect through driver-core list users, iterator/removal races, and WARNs for double-dead or invalid node state.
