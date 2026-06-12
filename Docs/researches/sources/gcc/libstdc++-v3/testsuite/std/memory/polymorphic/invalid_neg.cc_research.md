# Research: sources/gcc/libstdc++-v3/testsuite/std/memory/polymorphic/invalid_neg.cc

## Purpose
Negative constraint test for invalid `std::polymorphic` specializations and disallowed `T` categories.

## Important APIs/Data Structures
- Key APIs: `std::polymorphic`.
- Local helper types/aliases: `T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`.

## Control Flow
The file is compile-only and relies on top-level declarations, static assertions, and `dg-` directives instead of a runtime `main()`.

## Dependencies
- Headers: `<memory>`.

## Integration Points
This file integrates with the C++26 `std::polymorphic` implementation, allocator test scaffolding, and erased-base/derived models to validate value semantics under type erasure.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++26 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Diagnostic directives: 8 `dg-error` markers and 1 `dg-prune-output` filters.
