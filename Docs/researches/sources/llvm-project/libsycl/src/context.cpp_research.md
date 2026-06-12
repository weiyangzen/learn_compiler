# Research: sources/llvm-project/libsycl/src/context.cpp

## Purpose
Defines public `sycl::context` forwarding methods.

## Important APIs/Data Structures
Implements `context::get_backend`, `context::get_platform`, and `context::get_devices`, using `detail::createSyclObjFromImpl` and `ContextImpl::iterateDevices`.

## Control Flow
Calls read the stored context implementation, delegate backend/platform/device enumeration, wrap each `DeviceImpl` as a public `device`, and return value objects.

## Dependencies
Direct includes/imports: sycl/__impl/device.hpp, detail/context_impl.hpp, detail/platform_impl.hpp, cassert. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Assumes `impl` is non-null and device implementation pointers remain valid. Conversion through friend utilities must preserve ownership expectations.

## Test/Build Signals
Compile/link signal for context methods; runtime signal from contexts returning platform/devices consistently.
