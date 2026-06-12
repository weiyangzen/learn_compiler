# Research: sources/llvm-project/libsycl/include/sycl/sycl.hpp

## Purpose
Primary SYCL 2020 umbrella header for libsycl users.

## Important APIs/Data Structures
Includes the public implementation headers for context, device, selectors, event, exception, platform, queue, and USM functions.

## Control Flow
A user includes `<sycl/sycl.hpp>` and receives the current public libsycl surface through transitive includes.

## Dependencies
Direct includes/imports: sycl/__impl/context.hpp, sycl/__impl/device.hpp, sycl/__impl/device_selector.hpp, sycl/__impl/event.hpp, sycl/__impl/exception.hpp, sycl/__impl/platform.hpp, sycl/__impl/queue.hpp, sycl/__impl/usm_functions.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Forgetting a public header here makes the one-stop include incomplete; adding private-only headers can expose unstable internals.

## Test/Build Signals
Compile signal from downstream code using the umbrella include.
