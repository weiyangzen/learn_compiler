# Research: sources/libtool/libltdl/slist.c

## Purpose
This file implements a small generic singly linked list utility library used throughout libltdl for loader registries and similar internal chains. It supports both intrusive lists and boxed non-intrusive payloads.

## Important APIs/Data Structures
- Core list type `SList` from `slist.h`, with `next` and `userdata`.
- Destructive list operations:
  - `slist_delete`, `slist_remove`, `slist_concat`, `slist_cons`, `slist_reverse`, `slist_sort`.
- Query/iteration helpers:
  - `slist_find`, `slist_tail`, `slist_nth`, `slist_length`, `slist_foreach`.
- Boxing helpers:
  - `slist_box(const void *userdata)`.
  - `slist_unbox(SList *item)`.
- Sorting helper:
  - `slist_sort_merge` used by `slist_sort`.

## Control Flow
- Most operations are simple linear traversals over `next` pointers.
- `slist_delete` repeatedly invokes a caller-provided deleter on each node.
- `slist_remove` walks the list, applies a callback matcher, and destructively splices out the first matching node while returning the callback's chosen result.
- `slist_find` returns the first non-null callback result without modifying the list.
- `slist_concat` locates the tail of the first list and appends the second.
- `slist_cons` prepends one node to an existing list.
- `slist_sort` implements merge sort for linked lists:
  - split the list near the midpoint using a fast/slow traversal;
  - recursively sort halves;
  - merge them through `slist_sort_merge`.
- `slist_box` allocates a wrapper node around arbitrary payload data; `slist_unbox` returns the payload and frees the wrapper.

## Dependencies
- Standard headers: `assert.h`, `stdlib.h`.
- Local declarations from `slist.h`.

## Integration Points
- `lt_dlloader.c` stores `lt_dlvtable` pointers inside boxed `SList` nodes and uses several helpers here to maintain the loader registry.
- The generic callback signatures allow other internal libltdl subsystems to reuse the list layer without embedding loader-specific logic.

## Risks
- The boxed/unboxed dual-use model is flexible but easy to misuse; mixing intrusive and boxed nodes in one list is explicitly warned against.
- Destructive operations transfer ownership subtly. Callers that remove boxed nodes must remember to `slist_unbox` or otherwise free them correctly.
- None of the APIs enforce thread safety or protect against concurrent mutation during iteration.

## Test/Build Signals
- This file is in the core libltdl source list in `ltdl.mk`.
- The extensive comments document intended ownership patterns, suggesting past bug risk around memory leaks and stale-node handling.
- `lt_dlloader.c` exercises the boxed-list path directly, making loader-registry behavior a practical integration test for this utility.
