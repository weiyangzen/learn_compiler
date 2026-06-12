# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/indirect/invalid_neg.cc

## Purpose
Negative constraint test for invalid `std::indirect` specializations, such as mismatched allocators, references, arrays, and cv-qualified types.

## Important APIs/Data Structures
- Key APIs: `std::indirect`.
- Local helper types/aliases: `T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`.

## Control Flow
The file is compile-only and relies on top-level declarations, static assertions, and `dg-` directives instead of a runtime `main()`.

## Dependencies
- Headers: `<memory>`.

## Integration Points
This file integrates with the proposed C++26 `std::indirect` implementation and `testsuite_allocator.h` helpers to validate deep-copy/move semantics, allocator rules, and comparison contracts.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++26 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Diagnostic directives: 8 `dg-error` markers and 1 `dg-prune-output` filters.
