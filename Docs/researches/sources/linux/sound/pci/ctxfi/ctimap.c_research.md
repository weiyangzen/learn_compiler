# Research: sources/linux/sound/pci/ctxfi/ctimap.c

## Purpose
This file implements generic input-mapper list operations for ctxfi resources. It maintains a circular, ordered mapper chain and invokes a caller-supplied hardware programming callback whenever links change.

## Important APIs and Data Structures
The public functions are `input_mapper_add()`, `input_mapper_delete()`, and `free_input_mapper_list()`. They operate on `struct imapper` entries from `ctimap.h`, whose important fields are `slot`, `user`, `addr`, `next`, and `list`.

## Control Flow
`input_mapper_add()` inserts an entry into the mapper list sorted by `slot`. It handles the empty-list case by pointing the entry to itself, then programs it. For non-empty lists it updates the new entry's `next`, programs it, rewires the predecessor's `next`, and programs the predecessor. `input_mapper_delete()` rewires the predecessor to the deleted entry's successor; if deleting the sole node, it clears the entry fields and programs the cleared entry before removal. `free_input_mapper_list()` removes and frees all nodes.

## Dependencies
The implementation depends on Linux list helpers and `kfree()`. It has no direct hardware dependency; the `map_op` callback supplied by the caller performs hardware-specific writes.

## Integration Points
`ctsrc.c` uses these helpers through SRCIMP mapper operations. The callback there writes SRC input mapper RAM through `struct hw` callbacks.

## Risks
The list is assumed to be protected by the caller; this file does no locking. `list_entry()` is used on predecessor and successor positions, so corrupt list membership or deletion of entries not on the list would be unsafe. The sole-entry delete path clears caller-owned fields, which callers must expect.

## Test and Build Signals
Build coverage validates the list API. Runtime validation comes from SRCIMP map/unmap operations preserving correct input routing and not leaking mapper entries.
