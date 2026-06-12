# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/tsd_test.cpp

## Purpose
This file tests Scudo thread-specific data registries using a mock allocator, covering one shared cache, multiple shared caches, and exclusive per-thread caches.

## Important APIs/Data Structures
`MockAllocator<Config>` provides the allocator interface expected by `TSDRegistrySharedT` and `TSDRegistryExT`, including `init`, `initAllocator`, `commitBack`, `getTSDRegistry`, `callPostInitCallback`, and `unmapTestOnly`. Mock cache state is represented by a volatile `Canary`. Configs are `OneCache`, `SharedCaches`, and `ExclusiveCaches`. Tests use `initOnceMaybe`, `initThreadMaybe`, `ScopedTSD`, `setOption(Option::MaxTSDsCount)`, and TSD accessors.

## Control Flow
Initialization tests verify registry init calls allocator init once. Basic registry tests initialize minimally and fully, acquire a scoped TSD, inspect and mutate the canary. Threaded tests launch 32 threads, synchronize start with a condition variable, initialize thread state, acquire a TSD, set a per-thread canary, and repeatedly verify no other thread mutates it. Shared-registry count tests collect distinct TSD addresses before and after raising max TSD count to 16.

## Dependencies
The file includes `tsd_exclusive.h`, `tsd_shared.h`, the unit test shim, and C++ thread, mutex, condition-variable, set, type-traits, and allocation headers. Exclusive registry tests are skipped on Fuchsia.

## Integration Points
TSD registries provide per-thread caches and quarantine caches to the combined allocator. These tests validate initialization, locking, shared-cache scaling, and exclusive-cache isolation without needing real primary or secondary allocators.

## Risks
Concurrency tests are probabilistic and validate runtime isolation rather than every possible interleaving. Shared-cache canaries are not expected to stay zero, so exclusive and shared assertions differ. Thread-safety analysis is intentionally suppressed in helper bodies.

## Test/Build Signals
Passing tests confirm registry initialization, scoped locking, basic cache access, shared TSD count control, and thread-safe exclusive TSD behavior. Failures often indicate race or lock ownership problems in allocator fast paths.
