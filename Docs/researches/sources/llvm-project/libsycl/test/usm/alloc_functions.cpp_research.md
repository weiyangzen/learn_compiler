# Research: sources/llvm-project/libsycl/test/usm/alloc_functions.cpp

## Purpose
This lit test verifies USM allocation overloads and alignment behavior for device, host, shared, and parameterized allocation functions.

## Important APIs/Data Structures
The test uses `sycl::queue`, `context`, `device`, USM functions, `property_list`, `aspect::usm_shared_allocations`, and an `alignas(256)` struct. Helper lambdas `check` and `CheckAll` allocate multiple pointers, verify alignment, and free them.

## Control Flow
The test creates a queue, obtains context and device, then exercises untyped device/host/shared allocation overloads, typed overloads, and parameterized host allocations. Shared cases are conditional on the device reporting shared USM support.

## Dependencies
The test requires `any-device`, `%clangxx`, `%sycl_options`, `<sycl/sycl.hpp>`, and standard headers for size, I/O, and tuples.

## Integration Points
It directly tests `usm_functions.cpp`, queue accessors, context device enumeration, aspect checks, and backend `olMemAlloc`/`olMemFree` behavior.

## Risks
The test assumes the backend allocation alignment is at least fundamental alignment for untyped allocations and 256 bytes for the aligned type wrappers. It does not assert allocation failure behavior or invalid context/device combinations.

## Test/Build Signals
The `RUN` lines compile and execute the test. Alignment failures print the source line/case and assert.
