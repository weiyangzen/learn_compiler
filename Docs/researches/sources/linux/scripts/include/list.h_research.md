# Research: sources/linux/scripts/include/list.h

## Purpose
This header is a host-tool copy of core kernel list primitives, covering intrusive circular doubly linked lists and singly headed hash lists.

## Important APIs/Data Structures
It defines `container_of()`, list initialization macros, list add/delete/replace/move helpers, list state predicates, entry accessors, and forward/reverse/safe iteration macros. Hlist APIs include `INIT_HLIST_HEAD`, `INIT_HLIST_NODE`, `hlist_unhashed`, `hlist_del`, `hlist_del_init`, `hlist_add_head`, and hlist entry iterators.

## Control Flow
List operations mutate embedded `next` and `prev` links. Hlist operations maintain `next` and `pprev` so removal can update either a head pointer or previous node link. Iteration macros use `container_of()` to recover containing objects from embedded nodes.

## Dependencies
It includes `<stddef.h>` and `list_types.h`. It uses GNU C features such as `typeof`, statement expressions, and `_Static_assert` type checks.

## Integration Points
`hashtable.h` builds on hlist traversal. `genksyms` uses hlist nodes in `struct symbol` through the hashtable wrapper. Kconfig host code elsewhere uses list primitives for menu/choice lists.

## Risks
Intrusive lists require callers to manage object lifetime carefully. Poison values help catch use-after-delete only in debug-friendly contexts. Empty-list iteration macros assume callers do not dereference invalid first entries.

## Test/Build Signals
Signals are successful host builds under a GNU-compatible compiler and correct traversal/removal behavior in hashtable users.
