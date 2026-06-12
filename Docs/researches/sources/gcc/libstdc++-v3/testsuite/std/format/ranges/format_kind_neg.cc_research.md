# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/format_kind_neg.cc

## Purpose
Negative test ensuring the primary `std::format_kind` template is not instantiated for non-range types.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::format_kind`.

## Control Flow
The file is compile-only: it succeeds by parsing or instantiating declarations around `test` rather than by executing a runtime harness.

## Dependencies
- Headers: `<format>`.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++23 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Diagnostic directives: 7 `dg-error` markers and 0 `dg-prune-output` filters.
