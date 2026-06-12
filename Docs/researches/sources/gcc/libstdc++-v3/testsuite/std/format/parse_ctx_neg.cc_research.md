# Research: sources/gcc/libstdc++-v3/testsuite/std/format/parse_ctx_neg.cc

## Purpose
Negative compile coverage for `check_dynamic_spec`, especially LWG 4142 constraints on allowed and unique type packs.

## Important APIs/Data Structures
- Key APIs: `std::format_parse_context`, `std::wformat_parse_context`, `check_dynamic_spec`, `std::format`.

## Control Flow
The file is compile-only: it succeeds by parsing or instantiating declarations around `test_invalid` rather than by executing a runtime harness.

## Dependencies
- Headers: `<format>`.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Diagnostic tests are sensitive to constraint wording and template-instantiation timing; implementation refactors can break expected compile failures without changing runtime semantics.

## Test/Build Signals
- `dg-do compile` in C++26 mode.
- `VERIFY` count: 0; `static_assert` count: 1.
- Diagnostic directives: 12 `dg-error` markers and 0 `dg-prune-output` filters.
- Regression tags present: LWG 4142. check_dynamic_spec should require at least one type.
