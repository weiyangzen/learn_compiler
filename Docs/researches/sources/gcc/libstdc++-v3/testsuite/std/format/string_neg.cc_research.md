# Research: sources/gcc/libstdc++-v3/testsuite/std/format/string_neg.cc

## Purpose
Compile-time diagnostic coverage for invalid argument ids and missing formatter specializations in `std::format_string`.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::formatter`.
- Local helper types/aliases: `X`.

## Control Flow
The file is compile-only and relies on top-level declarations, static assertions, and `dg-` directives instead of a runtime `main()`.

## Dependencies
- Headers: `<format>`.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++20 mode.
- `VERIFY` count: 0; `static_assert` count: 0.
- Diagnostic directives: 4 `dg-error` markers and 1 `dg-prune-output` filters.
