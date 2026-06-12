# Research: sources/llvm-project/libsycl/include/sycl/__impl/detail/default_async_handler.hpp

## Purpose
Provides the default queue asynchronous exception handler.

## Important APIs/Data Structures
Defines inline `detail::defaultAsyncHandler(exception_list)` that rethrows each stored exception pointer, prints `what()` for SYCL exceptions, prints a fallback message for unknown exceptions, then terminates.

## Control Flow
When a queue is constructed without an explicit handler, this function can be stored as the handler. If asynchronous errors arrive, it reports them and calls `std::terminate`.

## Dependencies
Direct includes/imports: sycl/__impl/exception.hpp, iostream. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The handler is intentionally fatal. Output dependencies on `<iostream>` and exception rethrow behavior should not leak into no-exception configurations unexpectedly.

## Test/Build Signals
Compile signal through queue headers; runtime signal is process termination with diagnostics on async exceptions.
