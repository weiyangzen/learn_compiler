# Research: sources/llvm-project/libsycl/include/CL/sycl.hpp

## Purpose
Compatibility umbrella header for the historical `CL/sycl.hpp` include path.

## Important APIs/Data Structures
Includes the standard libsycl umbrella header `<sycl/sycl.hpp>`.

## Control Flow
A user includes `<CL/sycl.hpp>`; preprocessing forwards to `<sycl/sycl.hpp>` and exposes the same declarations.

## Dependencies
Direct includes/imports: sycl/sycl.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Removing this forwarding header breaks existing SYCL code using the old include spelling.

## Test/Build Signals
Compile-only signal: consumers should compile with either include path.
