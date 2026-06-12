# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_chained_origin_depot.cpp

## Purpose
`dfsan_chained_origin_depot.cpp` owns the singleton chained-origin depot used by DFSan origin tracking. It provides access to the depot and fork-safety lock/unlock wrappers.

## Important APIs/Data Structures
- Static `ChainedOriginDepot chainedOriginDepot` stores mappings from `(stack_id, previous_origin)` to chained origin ids.
- `GetChainedOriginDepot()` returns the singleton depot pointer.
- `ChainedOriginDepotLockBeforeFork()` and `ChainedOriginDepotUnlockAfterFork()` forward fork synchronization calls to the depot.

## Control Flow
Origin creation in `dfsan_origin.h` calls `GetChainedOriginDepot()->Put()` to create or find chain nodes. Origin reporting calls `Get()` to walk prior origin ids. Around fork, `dfsan_custom.cpp` locks this depot before `fork()` and unlocks it in parent/child afterward to avoid inherited inconsistent lock state.

## Dependencies
- Includes `dfsan_chained_origin_depot.h`.
- Uses sanitizer_common's `ChainedOriginDepot` implementation through the header.
- Integrated with `StackDepot` locks in `dfsan_custom.cpp` fork wrappers.

## Integration Points
- `Origin::CreateChainedOrigin()` inserts into this depot.
- `Origin::getNextChainedOrigin()` reads from this depot while printing origin traces.
- Fork handling pairs this depot with `StackDepotLockBeforeFork()` and `StackDepotUnlockAfterFork()`.

## Risks
- Depot operations are not async-signal-safe, so `dfsan.cpp` avoids creating new chains inside signal handlers.
- Fork synchronization must be kept in the same order as other depot locks to prevent deadlock.
- A corrupted or missing chained id makes origin trace reporting fail or warn about invalid origins.

## Test/Build Signals
- Origin-tracking tests that print chains exercise insertion and lookup through this singleton.
- Fork tests with origin tracking should validate that parent and child do not deadlock around depot locks.
