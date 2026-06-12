# Research: sources/linux/scripts/gdb/linux/lists.py

## Purpose
`lists.py` provides reusable GDB iterators and a consistency-check command for Linux `list_head` and `hlist` structures.

## Important APIs/data structures
- Cached types: `struct list_head`, `struct hlist_head`, and `struct hlist_node`.
- `list_for_each()` yields list node addresses.
- `list_for_each_entry()` wraps `container_of()` for typed entries.
- `hlist_for_each()` and `hlist_for_each_entry()` provide hlist traversal.
- `LxListChk` registers `lx-list-check`.

## Control flow
List iterators accept either a struct or pointer, validate type, then follow `next` pointers until returning to the head. The consistency checker walks `prev`/`next` links, reporting the first broken backlink/forwardlink or memory access failure, and prints node count on success.

## Dependencies
It depends on GDB Python and `linux.utils.container_of`.

## Integration points
Many sibling GDB helpers use these iterators to traverse kernel lists without duplicating container/list logic.

## Risks
Corrupt lists can cause traversal errors or long loops if corruption does not break at an accessible inconsistency. Uninitialized list heads are treated as empty with a warning in `list_for_each()`.

## Test/build signals
Signals include correct iteration over known kernel lists, `lx-list-check` reporting consistency for valid lists, and clear diagnostics for broken pointers.
