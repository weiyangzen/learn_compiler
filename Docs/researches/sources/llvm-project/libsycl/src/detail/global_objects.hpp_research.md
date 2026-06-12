# Research: sources/llvm-project/libsycl/src/detail/global_objects.hpp

## Purpose
This header declares global accessors for libsycl's offload topology cache, platform implementation cache, and static shutdown registration.

## Important APIs/Data Structures
The declared functions are `getOffloadTopologies`, `getPlatformCache`, and `registerStaticVarShutdownHandler`. The platform cache stores `std::unique_ptr<PlatformImpl>`, while topology storage uses `std::vector<OffloadTopology>`.

## Control Flow
Callers retrieve mutable references to process-wide vectors and populate them during first platform discovery. Shutdown registration is an explicit call that initializes a function-local static object in the implementation file.

## Dependencies
The header includes `detail/offload/offload_topology.hpp`, libsycl config, and standard memory/mutex/vector headers. It forward-declares `PlatformImpl`.

## Integration Points
`platform_impl.cpp` uses these declarations to discover and cache platform impls. `offload_topology.cpp` writes discovered device topology into the topology vector.

## Risks
Returning mutable references makes ordering and mutation discipline important. The included `<mutex>` is not used in this header, hinting that thread-safety relies on external initialization patterns rather than explicit locks here.

## Test/Build Signals
Any platform enumeration build pulls in this header. Runtime signal comes from `sycl-ls` and `platform_get_devices.cpp` because both force cache initialization.
