# Research: sources/llvm-project/libsycl/include/sycl/__impl/aspect.hpp

## Purpose
Declares SYCL device aspect identifiers.

## Important APIs/Data Structures
Defines `enum class aspect : std::uint32_t` with device type, USM, and capability aspects such as `cpu`, `gpu`, `accelerator`, and allocation support.

## Control Flow
Other headers and implementations pass `aspect` values to `device::has`, selectors, and platform capability checks.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp, cstdint. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Enum value stability matters for ABI and source compatibility. Missing aspects limit selector and USM feature reporting.

## Test/Build Signals
Header compile signal; downstream tests query aspects through devices/selectors.
