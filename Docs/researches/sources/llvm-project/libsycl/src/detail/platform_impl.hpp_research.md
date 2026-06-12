# Research: sources/llvm-project/libsycl/src/detail/platform_impl.hpp

## Purpose
This header declares `PlatformImpl`, the internal implementation backing `sycl::platform` and owning the root `DeviceImpl` objects for a liboffload platform.

## Important APIs/Data Structures
`PlatformImpl` stores `MOffloadPlatform`, `MOffloadPlatformIndex`, backend fields, `MRootDevices`, and `MDefaultContext`. It exposes static `getPlatforms` and `getPlatformImpl`, backend and raw-handle accessors, `has`, templated `getInfo`, `iterateDevices`, and `getDefaultContext`.

## Control Flow
Callers obtain all platforms through `getPlatforms`, then query info or enumerate devices. `getInfo` maps platform info descriptors to liboffload info names, queries expected size, strips the null terminator for `std::string`, and returns the result.

## Dependencies
The header includes SYCL backend/platform headers, `detail/device_impl.hpp`, `detail/offload/offload_utils.hpp`, `OffloadAPI.h`, and standard function/memory/string/type/vector headers. It forward-declares `ContextImpl`.

## Integration Points
This is the central bridge from public SYCL platform APIs to liboffload topology. It constructs `DeviceImpl`, provides default contexts to queues, and supplies backend identity to devices/events/platforms.

## Risks
Including `device_impl.hpp` while that header also includes `platform_impl.hpp` relies on include guards and forward declarations to avoid breakage. `has` uses all devices on the platform, matching SYCL platform aspect semantics but returning true for an empty device set would be a concern if empty platforms were ever created.

## Test/Build Signals
`platform_get_devices.cpp` validates enumeration and type filtering. `sycl-ls` validates platform info strings and backend identity through the public API.
