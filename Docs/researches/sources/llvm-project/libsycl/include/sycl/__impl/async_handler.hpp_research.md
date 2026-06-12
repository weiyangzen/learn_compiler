# Research: sources/llvm-project/libsycl/include/sycl/__impl/async_handler.hpp

## Purpose
Defines the SYCL asynchronous exception handler callback type.

## Important APIs/Data Structures
Forward-declares `exception_list` and aliases `async_handler` to `std::function<void(sycl::exception_list)>`.

## Control Flow
Queue constructors accept or default an `async_handler`; runtime code can later call it with accumulated asynchronous exceptions.

## Dependencies
Direct includes/imports: functional. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The signature is part of the public SYCL surface. Changing value/reference semantics affects user callbacks and queue construction overloads.

## Test/Build Signals
Compile signal from queue construction and async handler users.
