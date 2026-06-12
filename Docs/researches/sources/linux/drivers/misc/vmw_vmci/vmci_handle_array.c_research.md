# Research: sources/linux/drivers/misc/vmw_vmci/vmci_handle_array.c

## Purpose
`vmci_handle_array.c` implements a small dynamically growing array of VMCI handles used by contexts to track owned queue pairs, owned doorbells, and pending doorbell notifications.

## Important APIs/Data Structures
- `vmci_handle_arr_create()` allocates a flexible-array `struct vmci_handle_arr` with default or requested capacity and maximum capacity.
- `vmci_handle_arr_destroy()` frees the array.
- `vmci_handle_arr_append_entry()` appends a handle, growing the array with `krealloc()` up to `max_capacity`.
- `vmci_handle_arr_remove_entry()` removes a matching handle by swapping in the tail element.
- `vmci_handle_arr_remove_tail()` pops the last handle.
- `vmci_handle_arr_get_entry()`, `vmci_handle_arr_has_entry()`, and `vmci_handle_arr_get_handles()` expose lookup and raw entries.

## Control Flow
Creation rejects zero maximum capacity and initial capacity above maximum. A zero requested capacity becomes the default capacity capped by maximum. Append grows capacity by up to the current capacity when full, returns `VMCI_ERROR_NO_MEM` if maximum is reached or allocation fails, then stores the new handle. Removal is unordered: it finds the matching entry, decrements size, copies the last entry into the removed slot, and invalidates the old tail.

## Dependencies
This file depends on Linux slab allocation and `vmci_handle_array.h` for structure and VMCI handle helpers.

## Integration Points
- `vmci_context.c` uses arrays for queue pairs, doorbells, and pending doorbell notifications.
- `vmci_host.c` copies pending notification arrays to userspace.
- Queue-pair and doorbell modules indirectly depend on these arrays through context tracking.

## Risks
- Removal does not preserve order; callers must not rely on stable ordering except when intentionally popping arbitrary/tail entries.
- Allocations use `GFP_ATOMIC`, matching spinlock usage in context paths; switching allocation context could break callers under locks.
- `vmci_handle_arr_get_handles()` returns internal storage; callers must not modify it unless they own the array.
- Append takes `struct vmci_handle_arr **` because `krealloc()` can move storage; callers must pass the real owner pointer.

## Test/Build Signals
- Unit-style tests should cover create defaults, maximum-capacity enforcement, grow-on-append, duplicate handling by callers, unordered removal, tail removal, and invalid-index lookup.
- Integration signals include successful context create/destroy and pending notification transfer/copy.
