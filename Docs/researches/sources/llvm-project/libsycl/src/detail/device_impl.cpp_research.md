# Research: sources/llvm-project/libsycl/src/detail/device_impl.cpp

## Purpose
Defines internal `DeviceImpl` capability and type helpers.

## Important APIs/Data Structures
Implements `has(aspect)`, `getDeviceType`, `isCPU`, `isGPU`, `isAccelerator`, and `getBackend`.

## Control Flow
`has` maps aspect queries to device type checks or USM support booleans, while type/backend helpers retrieve info from the implementation or owning platform.

## Dependencies
Direct includes/imports: detail/device_impl.hpp, detail/platform_impl.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Several aspects are currently hard-coded false/true according to initial support. Incorrect USM aspect reporting can allow invalid allocations or hide valid functionality.

## Test/Build Signals
Runtime signal from `device::has` and selector behavior; compile/link signal for public device methods that forward here.
