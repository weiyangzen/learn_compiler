# Research: sources/llvm-project/libsycl/include/sycl/__impl/event.hpp

## Purpose
Declares public `sycl::event` objects representing asynchronous operation status.

## Important APIs/Data Structures
Defines copy/move/equality, `get_backend`, instance/static `wait`, templated `get_info`/`get_backend_info`, private shared `detail::EventImpl`, and hash support.

## Control Flow
Events wrap an implementation handle; `wait` forwards to the impl, and static `wait` iterates a vector of events.

## Dependencies
Direct includes/imports: sycl/__impl/backend.hpp, sycl/__impl/detail/config.hpp, sycl/__impl/detail/obj_utils.hpp, sycl/__impl/info/desc_base.hpp, memory, vector. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Shared ownership must track backend event handles safely. Info descriptor constraints are declared but definitions must exist for supported queries.

## Test/Build Signals
Compile/link signal through event API and runtime signal from `wait` completion.
