# Research: sources/linux/tools/firewire/list.h

## Purpose

`list.h` provides a minimal intrusive doubly linked list implementation used by the FireWire nosy dump tool.

## Important APIs and Data Structures

- `struct list` contains `next` and `prev` links.
- Initialization and state helpers: `list_init()` and `list_empty()`.
- Mutation helpers: `list_insert()`, `list_append()`, `list_prepend()`, and `list_remove()`.
- Container and iteration macros: `list_entry`, `list_head`, `list_tail`, `list_next`, and `list_for_each_entry`.

## Control Flow

Lists are circular with the head node pointing to itself when empty. Insertions splice `new_link` before a target link, while append/prepend choose the tail or head insertion point. Removal rewires neighbors but does not poison or reinitialize the removed link.

## Dependencies

This header has no external include dependencies but uses GNU `typeof` in iteration macros.

## Integration Points

`nosy-dump.h` embeds `struct list` in `struct subaction` and `struct link_transaction`; `nosy-dump.c` uses the helpers to maintain pending transactions and retry subaction lists.

## Risks

There is no type safety beyond the macros, no double-remove protection, and no reinitialization after removal. Misusing the sentinel head with `list_head()` or `list_tail()` on an empty list produces invalid container pointers.

## Test and Build Signals

Compile coverage comes from `nosy-dump.c`. Runtime signals include stable pending transaction traversal, no crashes during bus resets, and successful cleanup of request/response lists.
