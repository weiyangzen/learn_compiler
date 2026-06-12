# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_atomic_test.cpp

## Purpose
`sanitizer_atomic_test.cpp` verifies sanitizer atomic store/load and compare-exchange primitives across supported integer widths and memory orders.

## Important APIs/Data Structures
It defines `ValAndMagic<T>`, `CheckStoreLoad<T, load_mo, store_mo>()`, `CheckAtomicCompareExchange<T>()`, and gtests `SanitizerCommon.AtomicStoreLoad` and `SanitizerCommon.AtomicCompareExchangeTest`.

## Control Flow
The store/load tests write values through sanitizer atomic wrappers and check that adjacent magic fields are not corrupted. Compare-exchange tests verify success and failure paths, expected-value update behavior, and value preservation for several atomic types.

## Dependencies
It depends on `sanitizer_atomic.h`, gtest, sanitizer integer types, and compiler/platform support for the sanitizer atomic implementation.

## Integration Points
Sanitizer atomics underpin allocator state, thread registries, TLS tracking, and synchronization-free fast paths, so this file guards their basic ABI and memory-order API behavior.

## Risks
The tests check functional semantics, not full memory-model ordering under concurrency. Struct padding and alignment differences can affect the corruption checks if atomic type layouts change.

## Test/Build Signals
Runtime signal is passing atomic gtests across target architectures and word sizes. Build signal is all atomic wrapper overloads instantiating cleanly.
