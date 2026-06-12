# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/relops.cc

## Purpose
Exercises equality, ordering, mixed comparisons with `T`, hashing, and noexcept propagation for `std::indirect`.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `Obj`, `std`, `BoolConv`, `Comp`.

## Control Flow
`main()` drives the scenario by calling `test_relops()`, `test_comp_with_t()`, `test_hash()`, `test_noexcept_eq()`, `test_noexcept_rel()`, `test_noexcept()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<memory>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++26 mode.
- `VERIFY` count: 20; `static_assert` count: 20.
