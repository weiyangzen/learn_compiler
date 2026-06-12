# Research: sources/gcc/libobjc/objc-private/objc-list.h

## Purpose
`objc-private/objc-list.h` provides a tiny singly linked list utility used for runtime bookkeeping. It is intentionally generic so subsystems can enqueue arbitrary pointers without defining custom list types.

## Important APIs/Data Structures
The only data structure is `struct objc_list { void *head; struct objc_list *tail; }`. Inline helpers `list_cons`, `list_remove_head`, `list_mapcar`, and `list_free` implement allocation, head removal, traversal, and recursive destruction.

## Control Flow
`list_cons` allocates a new cell and prepends it, `list_remove_head` either copies the tail cell into the current head or clears the final node, `list_mapcar` iterates linearly, and `list_free` recursively walks to the end before freeing backward. There is no internal synchronization.

## Dependencies
The header depends on `objc_malloc` and `objc_free` being visible before inclusion, which is why it is used from runtime sources rather than public headers. It otherwise has no external data dependencies.

## Integration Points
`init.c` uses this list type pervasively for loaded modules, unresolved classes, delayed categories, deferred protocols, static instances, and class-tree subclass chains. The utility therefore underpins much of the runtime's deferred-work orchestration.

## Risks
`list_free` is recursive, so pathological long lists could consume stack space. The `list_remove_head` copy-over trick is efficient but subtle, and misuse from code holding external pointers to list nodes could lead to stale references.

## Test/Build Signals
Build success is simple because all helpers are inline. Runtime signals are correct queue-like and stack-like behavior in `init.c`, especially when categories or protocols are deferred and later drained without leaking or corrupting list topology.
