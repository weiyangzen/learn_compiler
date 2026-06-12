# Research: sources/llvm-project/libsycl/src/device.cpp

## Purpose
This file implements public `sycl::device` methods by delegating to `detail::DeviceImpl` and platform enumeration.

## Important APIs/Data Structures
Implemented APIs include type predicates, `get_platform`, `get_backend`, static `get_devices`, `create_sub_devices` template overloads, `has`, and `get_info` instantiations. It uses `detail::createSyclObjFromImpl` and `detail::getSyclObjImpl` conventions for public/private object bridging.

## Control Flow
`device::get_devices` iterates every cached `PlatformImpl` and asks each platform to emit matching devices. Sub-device creation overloads all throw `feature_not_supported`. Generic `get_info` delegates to `DeviceImpl`, while `info::device::platform` is specialized to return a public `sycl::platform`.

## Dependencies
The file includes the public internal device header, `detail/device_impl.hpp`, `detail/platform_impl.hpp`, and `<algorithm>`.

## Integration Points
Device enumeration is used by selectors, default queue construction, tests, and `sycl-ls`. Device info instantiations correspond to mappings in `DeviceImpl::getInfo`.

## Risks
Partitioning APIs exist but are nonfunctional, so callers depending on sub-devices receive exceptions. `get_devices` bypasses `platform::get_devices` to avoid repacking vectors, so platform iteration behavior must remain consistent.

## Test/Build Signals
`platform_get_devices.cpp` validates enumeration and device type info. `sycl-ls` exercises backend, platform, name, vendor, driver version, and device type reporting.
