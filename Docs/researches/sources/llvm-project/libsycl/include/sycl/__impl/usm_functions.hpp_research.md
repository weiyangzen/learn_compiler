# Research: sources/llvm-project/libsycl/include/sycl/__impl/usm_functions.hpp

## Purpose
Declares the SYCL USM allocation/free API surface.

## Important APIs/Data Structures
Provides typed and byte-count overloads for `malloc_device`, `aligned_alloc_device`, `malloc_host`, `aligned_alloc_host`, `malloc_shared`, `aligned_alloc_shared`, generic `malloc`/`aligned_alloc`, and `free` for context or queue.

## Control Flow
Typed templates multiply element count by `sizeof(T)` and forward to byte-count overloads. Queue overloads derive device/context from the queue; free overloads release memory through context or queue.

## Dependencies
Direct includes/imports: sycl/__impl/context.hpp, sycl/__impl/queue.hpp, sycl/__impl/usm_alloc_type.hpp, sycl/__impl/detail/config.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Size multiplication, alignment validation, zero-byte behavior, and context/device compatibility are key correctness points. Templates must forward properties without changing overload resolution.

## Test/Build Signals
Header compile signal plus link/runtime signal from non-template exported allocation definitions.
