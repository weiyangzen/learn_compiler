# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_chained_origin_depot.h

## Purpose
`dfsan_chained_origin_depot.h` declares accessors for DFSan's global chained-origin depot. The depot is the runtime storage for origin history edges.

## Important APIs/Data Structures
- `ChainedOriginDepot* GetChainedOriginDepot()` exposes the singleton depot.
- `ChainedOriginDepotLockBeforeFork()` and `ChainedOriginDepotUnlockAfterFork(bool fork_child)` provide fork hooks.
- The concrete `ChainedOriginDepot` type comes from `sanitizer_common/sanitizer_chained_origin_depot.h`.

## Control Flow
No control flow is implemented in this header. Callers use the declarations to insert, retrieve, and synchronize origin-chain storage through the implementation in `dfsan_chained_origin_depot.cpp`.

## Dependencies
- Includes sanitizer_common chained-origin depot and common type definitions.
- Used by `dfsan.cpp`, `dfsan_origin.h`, and `dfsan_custom.cpp`.

## Integration Points
- `dfsan_origin.h` depends on this header for origin id creation and traversal.
- `dfsan_custom.cpp` uses fork hook declarations to synchronize origin storage around `fork()`.

## Risks
- This header exposes a raw depot pointer, so callers must respect sanitizer_common depot locking and signal-safety constraints.
- The `fork_child` argument must be forwarded correctly so sanitizer_common can repair state in the child process.

## Test/Build Signals
- Build verifies that sanitizer_common exposes `ChainedOriginDepot`.
- Origin-chain and fork-with-origin tests are the main behavioral signals for this interface.
