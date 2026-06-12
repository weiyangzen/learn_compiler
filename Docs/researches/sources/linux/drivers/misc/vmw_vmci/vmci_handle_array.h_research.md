# Research: sources/linux/drivers/misc/vmw_vmci/vmci_handle_array.h

## Purpose
`vmci_handle_array.h` defines the handle-array container used internally by VMCI context and notification code.

## Important APIs/Data Structures
- `struct vmci_handle_arr` stores capacity, maximum capacity, current size, padding, and a flexible array of `struct vmci_handle` entries.
- `VMCI_HANDLE_ARRAY_DEFAULT_CAPACITY` selects an initial size intended to fit a small array near 64 bytes.
- Function declarations cover create, destroy, append, remove by handle, remove tail, get by index, membership test, raw handle pointer access, and size lookup.

## Control Flow
The inline `vmci_handle_arr_get_size()` returns the current size; all mutating behavior is implemented in `vmci_handle_array.c`. The API design expects callers to own synchronization around arrays.

## Dependencies
It includes VMCI definitions, Linux limits/types, and uses the `__counted_by(capacity)` annotation for flexible-array bounds metadata.

## Integration Points
- Used directly by `vmci_context.h` and `vmci_context.c`.
- Used by host notification copy code to export pending handles to userspace.
- Provides the array type passed through notification receive/release APIs.

## Risks
- No internal locking is provided; all callers must protect concurrent access.
- The raw-handle accessor exposes mutable internal memory.
- Flexible-array layout changes can affect allocation-size calculations in the implementation.

## Test/Build Signals
- Build catches compiler support and annotation compatibility.
- Runtime integration through context and notification paths confirms allocation and growth behavior under VMCI limits.
