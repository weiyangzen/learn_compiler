# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/access.cc

## Purpose
Exercises dereference and arrow access for `std::indirect`, including const access, derived wrappers, and moved-from state.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `Indirect`, `PublicBase`, `PrivateBase`.

## Control Flow
`main()` drives the scenario by calling `test_access()`, `test_all()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<vector>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 9; `static_assert` count: 1.
