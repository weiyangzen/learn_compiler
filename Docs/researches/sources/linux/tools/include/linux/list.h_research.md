# Research: sources/linux/tools/include/linux/list.h

## Purpose
Implements kernel doubly linked list and hlist primitives plus iteration helpers for tools.

## Important APIs/data structures
`struct list_head` operations such as `INIT_LIST_HEAD`, `list_add`, `list_add_tail`, `list_del`, `list_replace`, `list_move`, splice/cut helpers, entry and iteration macros, plus hlist operations `INIT_HLIST_*`, `hlist_add_head`, `hlist_del`, `hlist_move_list`, and hlist iteration macros.

## Control flow
List operations maintain circular next/prev links around a head sentinel. Deletion relinks neighbors and poisons removed entries. Iteration macros translate nodes to containers via `container_of`. Hlists maintain a singly headed list with `pprev` back pointers for O(1) deletion.

## Dependencies
Includes `linux/types.h`, `linux/poison.h`, `linux/kernel.h`, and `linux/compiler.h`; uses `WRITE_ONCE` and container helpers.

## Integration points
Backbone for hashtables, intrusive queues, and many kernel-derived data structures in tools code.

## Risks
No locking is built in. Using uninitialized or already-deleted nodes corrupts links; debug-list validation is only available if external debug functions are supplied.

## Test/build signals
List unit tests should cover add/delete/move/splice/cut, safe iteration during deletion, hlist deletion, and empty/singular predicates.
