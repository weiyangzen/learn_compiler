# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.order/memory_order_new.pass.cpp

## Purpose
This libc++ atomics order test checks the C++20 scoped `std::memory_order` enumerators and their compatibility aliases.

## Important APIs/Data Structures
- Primary API: `std::memory_order::{relaxed, consume, acquire, release, acq_rel, seq_cst}` and legacy constants such as `std::memory_order_relaxed`.
- No custom data structures are defined; the file focuses on enum/function availability and simple value behavior.
- `assert` or `static_assert` provides the conformance signal.

## Control Flow
- `main` uses static assertions to compare each legacy constant with the corresponding scoped enumerator.
- There is no threaded execution or shared-state synchronization in this file.

## Dependencies
- Standard headers used here: atomic.
- Test support dependency: test_macros.h.

## Integration Points
- Runs under libc++'s `test/std/atomics/atomics.order` suite.
- Provides basic API compatibility coverage for code using legacy and, where available, scoped memory-order names.
- Complements operation-specific tests that consume these memory-order values.

## Risks
- The test is unavailable before C++20, where the scoped enumerator spelling is not part of the API.
- Passing this file does not imply that operations using the orders implement the correct memory model.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17.
