# Research: sources/linux/drivers/gpu/drm/xe/display/xe_stolen.c

## Purpose
This file adapts Xe stolen-memory management to the shared Intel display stolen-memory interface.

## Important APIs/data structures
- `struct intel_stolen_node` stores the owning `xe_device` and allocated `xe_bo`.
- `xe_stolen_insert_node_in_range()` allocates a pinned BO at or within a stolen-memory range.
- `xe_stolen_remove_node()` releases the BO.
- Query helpers report whether stolen memory is initialized, whether a node is allocated, and the node offset, physical address, and size.
- `xe_display_stolen_interface` publishes the callback table.

## Control flow
Insert validates display access, rejects unsupported ranges, creates a stolen BO at the requested offset and size, and records it in the node. Remove unpins and releases the BO. Address helpers derive offsets from the BO resource cursor and map them through stolen-memory I/O offset helpers.

## Dependencies
The file depends on the Intel display parent interface, Xe resource cursors, Xe stolen declarations, the TTM stolen manager, and Xe validation helpers.

## Integration points
`xe_display.c` installs the interface so shared display code can reserve stolen ranges for display features such as inherited framebuffers or compression-related allocations.

## Risks
Range validation is important because stolen memory may be absent, platform-limited, or already reserved. The node structure owns a BO, so double removal or querying an unallocated node must be avoided. Physical address reporting depends on correct stolen manager offsets.

## Test/build signals
Build signal is linkage of `xe_display_stolen_interface`. Runtime signals include successful stolen allocations on integrated platforms, clean fallback when stolen memory is absent, and correct offsets for display consumers.
