# Research: sources/llvm-project/libsycl/src/detail/global_objects.cpp

## Purpose
This file defines libsycl process-wide caches for offload topology and platform implementations, plus a shutdown helper that calls `olShutDown` before liboffload static objects are torn down.

## Important APIs/Data Structures
`StaticVarShutdownHandler` is a function-local static helper with a destructor calling `olShutDown`. `getOffloadTopologies` returns a static vector sized by `OL_PLATFORM_BACKEND_LAST`. `getPlatformCache` returns a static vector of `PlatformImplUPtr`.

## Control Flow
The first platform discovery path initializes liboffload and registers the shutdown handler. Consumers then populate the topology vector and platform cache once. At shared library unload or program exit, the handler destructor shuts liboffload down while suppressing errors.

## Dependencies
The file includes `detail/global_objects.hpp`, `detail/platform_impl.hpp`, and Windows headers conditionally. It depends on `OffloadAPI.h` indirectly through the topology/global headers.

## Integration Points
`PlatformImpl::getPlatforms` and `discoverOffloadDevices` use these global caches. The shutdown handler is registered after device discovery and before platform cache population returns.

## Risks
Static destruction order is the core risk this file manages. The caches are not explicitly cleared before `olShutDown`, so code that accesses platforms during shutdown could use invalid backend state. There is no explicit mutex around cache mutation; one-time initialization must remain safe through C++ local static semantics.

## Test/Build Signals
`platform::get_platforms`, `sycl-ls`, and lit device detection exercise initialization. Shutdown ordering is harder to observe and would need process-exit tests or sanitizers.
