# Research: sources/linux/scripts/include/list_types.h

## Purpose
This header defines the bare node types used by the host-side list and hlist helpers.

## Important APIs/Data Structures
`struct list_head` stores `next` and `prev` pointers for circular doubly linked lists. `struct hlist_head` stores the first hlist node. `struct hlist_node` stores `next` and `pprev`, where `pprev` points to the previous link slot.

## Control Flow
There is no logic in this file. The layout enables `list.h` operations to insert, remove, and traverse intrusive lists by mutating embedded node fields.

## Dependencies
It has no include dependencies and is guarded by `LIST_TYPES_H`.

## Integration Points
Included by `list.h` and directly by `genksyms.h` for `struct hlist_node` in `struct symbol`.

## Risks
Any layout change would break all intrusive list users. The types do not encode ownership or initialization state, so misuse is caught only by callers or poison/debug behavior in helpers.

## Test/Build Signals
Signals are successful compilation of list users and correct object layout for embedded list/hlist members.
