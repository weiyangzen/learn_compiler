# Research: sources/llvm-project/libsycl/include/sycl/__impl/info/platform.hpp

## Purpose
Declares SYCL platform information descriptors.

## Important APIs/Data Structures
Defines `info::platform::{version,name,vendor}` descriptors tagged for `sycl::platform`, each returning `std::string`.

## Control Flow
`platform::get_info<Param>` uses these descriptors to request backend platform metadata.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp, sycl/__impl/info/desc_base.hpp, string. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Descriptor tags and return types must match implementation explicit instantiations and SYCL API expectations.

## Test/Build Signals
Compile/link signal for platform info queries.
