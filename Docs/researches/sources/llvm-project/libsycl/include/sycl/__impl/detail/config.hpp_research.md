# Research: sources/llvm-project/libsycl/include/sycl/__impl/detail/config.hpp

## Purpose
Central configuration header for libsycl visibility, namespace, ABI, and language-level requirements.

## Important APIs/Data Structures
Defines `_LIBSYCL_EXPORT`, namespace open/close macros, ABI inline namespace use, and static assertions requiring C++17 or later.

## Control Flow
Every public header includes this before declarations; macros wrap symbols in the configured SYCL namespace and control shared-library exports.

## Dependencies
Direct includes/imports: sycl/__impl/version.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
A macro error changes exported ABI names or symbol visibility globally. The C++17 assertion intentionally rejects older build modes.

## Test/Build Signals
Compile-time static assertions and symbol visibility behavior across all libsycl headers.
