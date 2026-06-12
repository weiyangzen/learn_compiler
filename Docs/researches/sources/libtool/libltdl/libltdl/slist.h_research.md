# Research: sources/libtool/libltdl/libltdl/slist.h

## Purpose
This header defines a generic singly linked list API used by libltdl and optionally by external code, supporting both intrusive lists and boxed userdata nodes.

## Important APIs/data structures
- `SList` struct with `next` and `userdata`.
- Callback typedefs `SListCallback` and `SListCompare`.
- Core list APIs: `slist_concat`, `slist_cons`, `slist_delete`, `slist_remove`, `slist_reverse`, `slist_sort`, `slist_tail`, `slist_nth`, `slist_find`, `slist_length`, `slist_foreach`, `slist_box`, and `slist_unbox`.
- Under `LTDL`, inclusion brings in `lt__glibc.h` and `lt_system.h`; otherwise `LT_SCOPE` is defined away.

## Control flow
This file is interface-only. It defines the structural invariant that any intrusive list item can be cast to `SList *` if its first field is a compatible `next` pointer, and it declares operations for list construction, traversal, sorting, search, deletion, and boxing/unboxing of opaque userdata.

## Dependencies
- `<stddef.h>`.
- `lt__glibc.h` and `lt_system.h` when compiled as part of libltdl.

## Integration points
- `lt__glibc.h` remaps these APIs to `lt__slist_*` names for internal use.
- Suitable for internal libltdl registries and handle chains, although the actual uses are outside the listed subset.

## Risks
- The intrusive-list convention depends on callers placing the link field first; misuse causes unsafe casts.
- Memory management is explicitly caller-owned except where boxed nodes are used, so lifetime bugs are easy if ownership is unclear.
- Sorting and search semantics depend entirely on user callbacks.

## Test/build signals
- Build-time signal is successful compilation under both `LTDL` and non-`LTDL` modes.
- Runtime correctness would typically be exercised by unit tests around list operations, though no direct tests are shown in this file.
