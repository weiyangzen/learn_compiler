# Research: sources/llvm-project/libsycl/src/detail/offload/offload_topology.cpp

## Purpose
This file discovers liboffload devices and organizes them into per-backend platform/device topologies for later `PlatformImpl` construction.

## Important APIs/Data Structures
It implements `OffloadTopology::getPlatforms`, `OffloadTopology::getDevices`, `OffloadTopology::registerNewPlatformsAndDevices`, and free function `discoverOffloadDevices`. Discovery uses `Platform2DevContainer`, an array indexed by `ol_platform_backend_t`, and `range_view` slices into topology-owned vectors.

## Control Flow
`discoverOffloadDevices` calls `olInit`, iterates devices with `olIterateDevices`, queries each device's platform and backend, filters unknown/host/out-of-range backends, then records platform-device pairs in backend-specific containers. Each populated container is registered into the matching global `OffloadTopology`.

## Dependencies
The file depends on `global_objects.hpp`, `offload_topology.hpp`, `offload_utils.hpp`, `<array>`, and liboffload APIs such as `olInit`, `olIterateDevices`, `olGetDeviceInfo`, and `olGetPlatformInfo`.

## Integration Points
`PlatformImpl::getPlatforms` calls discovery once before building platform objects. The topology data determines which root devices each `PlatformImpl` sees.

## Risks
The implementation relies on liboffload returning devices sorted by backend and platform. `registerNewPlatformsAndDevices` reserves `MDevices` using platform-device pair count but stores `range_view` pointers into `MDevices`; future reallocations would invalidate those pointers. Device probe failures are silently ignored, which is user-friendly but can hide backend setup issues.

## Test/Build Signals
`sycl-ls` and lit configuration depend on this path to find devices. `platform_get_devices.cpp` checks that platforms and device-type queries remain internally consistent.
