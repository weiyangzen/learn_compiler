# Research: sources/llvm-project/libsycl/src/detail/device_image_wrapper.hpp

## Purpose
Declares program and device-image manager helpers for offload binaries.

## Important APIs/Data Structures
Defines non-copyable `ProgramWrapper` holding `ol_program_handle_t`, and movable `DeviceImageManager` holding an `llvm::object::OffloadBinary`, a device-to-program map, and `getOrCreateProgram`.

## Control Flow
A device image manager owns one offload binary and lazily materializes backend programs per `ol_device_handle_t`.

## Dependencies
Direct includes/imports: sycl/__impl/detail/config.hpp, llvm/Object/OffloadBinary.h, OffloadAPI.h, memory, unordered_map. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The unordered-map key is a raw offload device handle, so handle identity and lifetime must be stable. Move semantics must not invalidate outstanding program handles.

## Test/Build Signals
Compile/link signal with the wrapper implementation and program manager code.
