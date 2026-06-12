# Research: sources/llvm-project/libsycl/src/detail/platform_impl.cpp

## Purpose
This file implements `PlatformImpl`, including one-time platform discovery, lookup by raw liboffload handle, root device construction, aspect aggregation, device iteration, and default context access.

## Important APIs/Data Structures
Implemented methods are `getPlatformImpl`, `getPlatforms`, the constructor, `getRootDevices`, `has`, `iterateDevices`, and `getDefaultContext`. The constructor fills backend fields, root device vector, and `MDefaultContext`.

## Control Flow
`getPlatforms` uses a function-local static lambda to call `discoverOffloadDevices`, register shutdown handling, and build platform impls from every topology platform. The constructor queries backend info, finds the corresponding topology, creates `DeviceImpl` objects for the platform's device range, and creates a default context.

## Dependencies
The file includes object utilities, `context_impl.hpp`, `device_impl.hpp`, `global_objects.hpp`, and `platform_impl.hpp`. It depends on liboffload platform info APIs and helper conversions.

## Integration Points
Public `platform::get_platforms`, `device::get_devices`, `device_selector`, and `sycl-ls` all depend on this cache. Queue construction uses `getDefaultContext` through the selected device's platform.

## Risks
The first-call initialization path assumes discovery succeeds and is globally sufficient for the process lifetime. `iterateDevices(automatic)` returns the first root device as a temporary solution, so default selection is not backend-informed. Unsupported host/custom/accelerator queries silently return no devices.

## Test/Build Signals
`platform_get_devices.cpp` exercises `iterateDevices` behavior for all, cpu, gpu, accelerator, custom, automatic, and host. `lit.cfg.py` and `sycl-ls` exercise discovery and platform info.
