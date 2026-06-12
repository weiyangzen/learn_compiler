# Research: sources/linux/include/linux/list_private.h

## Purpose
Provides list traversal macros for structures whose embedded `struct list_head` member is private and accessed via `ACCESS_PRIVATE`. It mirrors public `list.h` entry and iterator helpers while respecting private-member access patterns.

## Important APIs/Data Structures
There are no new structures. Core macros include `list_private_entry`, `list_private_first_entry`, `list_private_last_entry`, `list_private_next_entry`, `list_private_prev_entry`, circular next/prev helpers, head tests, forward/reverse iterators, continue/from variants, safe deletion iterators, and `list_private_safe_reset_next`.

## Control Flow
The macros compute the private member offset through `ACCESS_PRIVATE`, recover the containing object, and expand to `for` loops equivalent to standard list iteration. Safe variants cache the next or previous object before the loop body so the current object can be removed.

## Dependencies
Includes `linux/compiler.h` for `ACCESS_PRIVATE` and `linux/list.h` for list primitives such as `list_is_last`, `list_is_first`, and `list_is_head`.

## Integration Points
Useful for subsystems that intentionally hide list nodes while still needing generic list traversal internally or in friend-like code.

## Risks
The macros depend on `ACCESS_PRIVATE` resolving the correct private member. Empty-list use has the same constraints as `list_first_entry`: callers must not dereference a first entry unless the list is non-empty or the iterator pattern handles the head sentinel.

## Test/Build Signals
Build failures typically indicate wrong private member identifiers or missing `ACCESS_PRIVATE` support. Runtime signals match standard list misuse: invalid offsets, head-as-entry dereferences, or stale safe-iterator state.
