# Research: sources/llvm-project/libsycl/include/sycl/__impl/usm_alloc_type.hpp

## Purpose
Declares unified shared memory allocation kind identifiers.

## Important APIs/Data Structures
Defines `sycl::usm::alloc` with `host`, `device`, `shared`, and `unknown` values.

## Control Flow
USM allocation APIs use the enum to select allocation flavor and report/query allocation kind.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Enum values map to runtime allocation semantics and should remain stable.

## Test/Build Signals
Compile signal from USM function declarations and runtime signal from allocation dispatch.
