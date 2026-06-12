# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to_n.verify.cpp

## Purpose
This verify test ensures the non-locale `std::format_to_n` overloads reject invalid compile-time format strings. It is the negative companion to the runtime `format_to_n` pass test.

## Important APIs/Data Structures
The test targets `std::format_to_n(out, 42, fmt, args...)` and the wide-character overload when enabled. `extern` output pointers provide target iterator types without requiring definitions.

## Control Flow
`void f()` lists malformed format strings and invalid argument/specifier combinations: unmatched braces, missing arguments, invalid string flags, invalid locale specifier use on strings, nested width using a string, precision for integer presentation on strings, and incompatible `d` presentation. Each call has expected compiler diagnostics.

## Dependencies
The file includes `<format>` and `test_macros.h`. It relies on compile-time format string checking and the libc++ verify runner.

## Integration Points
This test protects the `basic_format_string` checking path used by public `format_to_n` overloads. It overlaps in error cases with locale-specific verify coverage but exercises the non-locale overload set.

## Risks
The expected diagnostics intentionally check implementation-specific wording around consteval failure. Changes to diagnostic phrasing or internal helper names can require test maintenance without a functional regression.

## Test/Build Signals
The file is unsupported before C++20 and marked `XFAIL` for missing floating-point `to_chars`. Passing the verify test means each annotated line is rejected during compilation.
