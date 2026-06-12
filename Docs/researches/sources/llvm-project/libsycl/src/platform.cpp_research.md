# Research: sources/llvm-project/libsycl/src/platform.cpp

## Purpose
This file implements public `sycl::platform` methods over `detail::PlatformImpl`.

## Important APIs/Data Structures
Implemented APIs are `get_backend`, static `get_platforms`, `get_devices`, `has`, and templated `get_info` instantiations for version, name, and vendor.

## Control Flow
`get_platforms` retrieves cached platform implementations, wraps each in a public `platform`, and returns a vector. `get_devices` asks the implementation to iterate matching device impls and wraps each in a public `device`. Info and aspect calls delegate to the implementation.

## Dependencies
The file includes public/internal device and platform headers plus `detail/device_impl.hpp` and `detail/platform_impl.hpp`.

## Integration Points
This is the public entry point for discovery used by `sycl-ls`, lit feature detection, and platform/device tests.

## Risks
The wrapper assumes every entry in `PlatformImpl::getPlatforms()` is non-null. It does not reserve device vector capacity in `get_devices`, so repeated packing is simple but not optimized.

## Test/Build Signals
`platform_get_devices.cpp` directly targets this API. `sycl-ls` also exercises platform info and device enumeration.
