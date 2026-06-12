# Research: sources/gcc/libstdc++-v3/testsuite/std/format/parse_ctx.cc

## Purpose
Exercises `std::format_parse_context` construction, indexing mode transitions, and formatter parsing for multiple built-in formatters.

## Important APIs/Data Structures
- Key APIs: `std::format_parse_context`, `std::wformat_parse_context`, `check_dynamic_spec`, `std::format`, `std::formatter`, `std::formattable`.
- Local helper types/aliases: `S`, `std`, `X`, `Type`.

## Control Flow
Control flow is helper-driven: the file builds compile-time or runtime scenarios through small `test*` functions and uses assertions as the terminal observation points.

## Dependencies
- Headers: `<format>`, `<testsuite_hooks.h>`, `<stdfloat>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Feature-test macro checks are brittle by design: any macro value skew immediately breaks compilation or preprocessing. Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++20 mode.
- `VERIFY` count: 275; `static_assert` count: 13.
- Feature-test/build macros touched: `__cpp_lib_format`, `__cpp_lib_format_ranges`.
