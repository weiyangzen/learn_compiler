# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/atomic_test.cpp

## Purpose
`atomic_test.cpp` verifies Scudo's atomic helper load, store, and compare-exchange wrappers for all supported integer atomic widths.

## Important APIs and Data Structures
`ValAndMagic<T>` wraps an atomic value between two sentinel fields to detect overwrite. `checkStoreLoad<T, LoadMO, StoreMO>` tests loads and stores under several memory-order combinations. `checkAtomicCompareExchange<T>` validates successful and failed strong compare-exchange behavior.

## Control Flow
For each atomic type, store/load tests write byte-filling values directly, load through `atomic_load`, overwrite with `-1`, store through `atomic_store`, and verify sentinels remain unchanged. Compare-exchange tests first replace an old value with a new value, then retry with the stale expected value and verify failure updates the expected value.

## Dependencies
The file includes the Scudo unit-test harness and `atomic_helpers.h`.

## Integration Points
Scudo stats, stack depot, quarantine, and many allocator state fields use these atomic helpers. This test provides basic confidence that wrapper semantics are correct for `atomic_u8`, `atomic_u16`, `atomic_u32`, `atomic_u64`, and `atomic_uptr`.

## Risks
The test is single-threaded and does not prove inter-thread ordering behavior. It mainly validates type widths, storage integrity, and wrapper call semantics.

## Test and Build Signals
The tests run under `ScudoAtomicTest` and are included in the main Scudo unit-test target. Passing indicates the target compiler/platform atomic helper definitions work for supported scalar types.
