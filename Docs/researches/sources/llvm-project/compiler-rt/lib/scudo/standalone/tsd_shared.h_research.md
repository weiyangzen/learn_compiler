# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tsd_shared.h

## Purpose
Implements the shared Scudo TSD registry, where a bounded array of TSDs is shared across threads and chosen via TLS plus lock contention heuristics.

## Important APIs/Data Structures
`TSDRegistrySharedT`, nested `ScopedTSD`, TLS-slot helpers, `setNumberOfTSDs`, `getTSDAndLockSlow`, and `CoPrimes`/`CurrentIndex` state are central.

## Control Flow
Initialization creates all TSDs, chooses the active count from CPU count and defaults, and stores current TSD pointers in platform TLS or compiler TLS. Fast path locks the current TSD; slow path samples alternative TSDs using coprime walks and precedence timestamps, then updates TLS.

## Dependencies
Depends on `tsd.h`, Scudo TLS-slot support when enabled, atomics, mutexes, and allocator callbacks.

## Integration Points
Shared registry is the contention-scaled allocator-cache layer for platforms/configs not using exclusive per-thread TSDs. Stats and cache drain can iterate active shared TSDs.

## Risks
The TLS word uses bit 0 for `DisableMemInit`, requiring TSD alignment. Reducing `MaxTSDsCount` is rejected. Slow-path selection is heuristic and can contend under adversarial load.

## Test/Build Signals
Build signals cover platform TLS and fallback TLS variants. Runtime signals include `getStats` output, cache drain over `NumberOfTSDs`, and option handling for `MaxTSDsCount` and thread mem-init disable.
