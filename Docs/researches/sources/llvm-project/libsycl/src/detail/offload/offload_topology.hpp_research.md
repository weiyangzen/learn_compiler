# Research: sources/llvm-project/libsycl/src/detail/offload/offload_topology.hpp

## Purpose
This header declares the in-memory topology model used to group liboffload platforms and devices by backend before SYCL platform/device objects are created.

## Important APIs/Data Structures
`range_view<T>` is a lightweight pointer/length iterable view. `Platform2DevContainer` is a vector of platform/device handle pairs. `OffloadTopology` stores `MPlatforms`, `MDevices`, `MDeviceRange`, and `MBackend`, and exposes `getPlatforms`, `getDevices`, `registerNewPlatformsAndDevices`, and `getBackend`.

## Control Flow
Discovery code feeds sorted platform/device pairs into an `OffloadTopology`. The topology appends devices, opens a new platform range when the platform handle changes, and extends the current range for additional devices on the same platform.

## Dependencies
The header depends on libsycl config, `OffloadAPI.h`, `<cassert>`, and `<vector>`. It uses raw liboffload handles throughout.

## Integration Points
`global_objects` owns one topology per backend index. `platform_impl.cpp` reads platform and device ranges from these topologies to instantiate `PlatformImpl` and `DeviceImpl`.

## Risks
`range_view` carries raw pointers into `MDevices`, so vector stability is critical after registration. The data model assumes each backend enum value can serve as an index into the global topology vector.

## Test/Build Signals
Platform enumeration and `sycl-ls` provide indirect validation. A targeted test with multiple platforms per backend would be useful for range grouping correctness.
