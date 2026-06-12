# Research: sources/llvm-project/libsycl/src/detail/offload/offload_utils.cpp

## Purpose
This file implements conversion and formatting helpers that translate between liboffload enums/results and SYCL-facing enums/exceptions.

## Important APIs/Data Structures
Implemented functions include `stringifyErrorCode`, `convertBackend`, `convertDeviceTypeToOL`, `convertDeviceTypeToSYCL`, and `getOlAllocType`. They convert `ol_errc_t`, `ol_platform_backend_t`, `ol_device_type_t`, and `ol_alloc_type_t` values.

## Control Flow
Each conversion is a switch over a liboffload or SYCL enum. Known values return mapped values; unsupported values throw `sycl::exception` with runtime or invalid error codes. Error stringification returns enum token names or `"Unknown error code"`.

## Dependencies
The file includes `detail/offload/offload_utils.hpp`, which provides SYCL exception types and `OffloadAPI.h`.

## Integration Points
Platform/device info, USM allocation, queue/event synchronization, and program management all use these conversions or their header-side wrappers. `convertBackend` defines the visible backend mapping used by `platform`, `device`, `queue`, and `sycl-ls`.

## Risks
Backend support is deliberately limited to Level Zero, CUDA, and AMDGPU-as-HIP; unknown and host backend handling occurs elsewhere. `convertDeviceTypeToSYCL` only accepts GPU and CPU, so accelerator or default device types returned by liboffload would throw.

## Test/Build Signals
`platform_get_devices.cpp` and `sycl-ls` exercise backend and device-type conversion. `alloc_functions.cpp` exercises USM allocation kind conversion.
