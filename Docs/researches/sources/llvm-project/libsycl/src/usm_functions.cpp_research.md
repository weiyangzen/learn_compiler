# Research: sources/llvm-project/libsycl/src/usm_functions.cpp

## Purpose
This file implements SYCL USM allocation and deallocation free functions over liboffload memory allocation APIs.

## Important APIs/Data Structures
Implemented APIs include `malloc_device`, `malloc_host`, `malloc_shared`, parameterized `malloc` overloads, and `free` overloads for context and queue. Helper `getAspectByAllocationKind` maps `usm::alloc` to the required SYCL aspect.

## Control Flow
Convenience overloads normalize to `malloc(numBytes, device, context, kind, property_list)`. The core allocation validates that the device belongs to the context, checks required USM aspect support, returns `nullptr` for zero bytes, then calls `olMemAlloc`; backend allocation failure returns `nullptr` rather than throwing. `free` calls `olMemFree`.

## Dependencies
The file includes USM function declarations, `detail/device_impl.hpp`, `detail/offload/offload_utils.hpp`, `OffloadAPI.h`, and `<algorithm>`.

## Integration Points
Public tests allocate via queue, device/context, typed, untyped, property-list, and parameterized overloads. The implementation uses queue/device/context public APIs and private device handles.

## Risks
`malloc_host` checks whether any context device supports host USM but its error text says all devices do not support it; semantics should be reviewed against SYCL requirements. Allocation properties are accepted but ignored. Returning `nullptr` on backend failure may make error diagnosis harder.

## Test/Build Signals
`alloc_functions.cpp` directly exercises allocation overloads, alignment expectations, shared allocation gating, and deallocation through queue.
