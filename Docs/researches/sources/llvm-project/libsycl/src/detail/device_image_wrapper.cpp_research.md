# Research: sources/llvm-project/libsycl/src/detail/device_image_wrapper.cpp

## Purpose
Implements wrappers around offload device images and loaded programs.

## Important APIs/Data Structures
Defines `ProgramWrapper` construction/destruction around `olCreateProgram`/`olDestroyProgram`, and `DeviceImageManager::getOrCreateProgram` cache lookup/insertion.

## Control Flow
When a program is requested for a device handle, the manager returns a cached program or constructs one from the offload binary image bytes and stores it by device handle.

## Dependencies
Direct includes/imports: detail/device_image_wrapper.hpp, detail/offload/offload_utils.hpp. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
Program lifetime and cache ownership must match offload API handles. Failed creation throws through offload utilities; destruction ignores destroy errors.

## Test/Build Signals
Runtime signal from successful offload program creation and reuse; link signal against OffloadAPI utilities.
