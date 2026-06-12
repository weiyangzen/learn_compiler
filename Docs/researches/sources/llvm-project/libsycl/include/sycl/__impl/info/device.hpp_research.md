# Research: sources/llvm-project/libsycl/include/sycl/__impl/info/device.hpp

## Purpose
Declares SYCL device information descriptors and partition enums.

## Important APIs/Data Structures
Defines `partition_property`, `partition_affinity_domain`, `info::device::{device_type,name,vendor,driver_version,platform}` descriptors with return types.

## Control Flow
`device::get_info<Param>` accepts these descriptors and returns the descriptor’s `return_type`, while implementation code maps them to backend/offload data.

## Dependencies
Direct includes/imports: sycl/__impl/aspect.hpp, sycl/__impl/detail/config.hpp, sycl/__impl/info/desc_base.hpp, sycl/__impl/info/device_type.hpp, cstdint, string. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Descriptor return types are public API. Missing descriptors limit conformance, while wrong tags break SFINAE.

## Test/Build Signals
Header compile signal and explicit instantiation/link signal for supported descriptors.
