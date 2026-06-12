# Research: sources/linux/include/linux/klist.h

## Purpose
This header defines a reference-counted, lock-protected list abstraction used where list nodes require get/put lifecycle callbacks during traversal and removal.

## Important APIs/Data Structures
`struct klist` contains a spinlock, list head, and optional node get/put callbacks. `struct klist_node` stores a private owning list pointer, list node, and `struct kref`. `struct klist_iter` tracks traversal state.
APIs include `klist_init()`, add-head/tail/before/behind functions, `klist_del()`, `klist_remove()`, `klist_node_attached()`, iterator init/exit, and `klist_prev()`/`klist_next()`.

## Control Flow
Clients initialize a list with lifecycle callbacks, add nodes, and iterate through `klist_iter`. Iteration obtains/releases node references so nodes can be removed safely while traversal is active. Removal detaches nodes and drops references according to klist rules.

## Dependencies
It depends on spinlocks, `struct kref`, and standard list primitives.

## Integration Points
Klists are used by driver core style object collections where devices or buses need safe traversal while objects can disappear.

## Risks
`n_klist` is private and must not be accessed directly. Callback correctness is essential for object lifetime. Iterator users must call `klist_iter_exit()` to release held references.

## Test/Build Signals
Tests should cover add/remove during traversal, callback pairing, iterator cleanup, attached-state queries, and concurrent traversal/removal under lockdep.
