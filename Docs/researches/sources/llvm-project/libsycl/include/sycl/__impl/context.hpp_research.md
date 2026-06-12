# Research: sources/llvm-project/libsycl/include/sycl/__impl/context.hpp

## Purpose
Declares the public `sycl::context` object wrapper.

## Important APIs/Data Structures
Defines copy/move/equality, `get_backend`, `get_platform`, `get_devices`, templated `get_info`/`get_backend_info`, private shared `detail::ContextImpl`, and `std::hash` support.

## Control Flow
A context owns/shared-references a `ContextImpl`; public methods forward to implementation and convert implementation objects back to public `platform`/`device` wrappers.

## Dependencies
Direct includes/imports: sycl/__impl/backend.hpp, sycl/__impl/info/desc_base.hpp, sycl/__impl/detail/config.hpp, sycl/__impl/detail/obj_utils.hpp, memory, vector. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The wrapper’s shared ownership and friend-based impl access must stay consistent with source implementations. Incomplete info descriptors are constrained through `is_context_info_desc_t`.

## Test/Build Signals
Compile/link signal from `src/context.cpp` definitions and any user code invoking context queries.
