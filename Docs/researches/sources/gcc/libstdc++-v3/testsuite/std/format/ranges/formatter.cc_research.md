# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/formatter.cc

## Purpose
Covers custom `std::range_formatter` customization points such as brackets and separators, nested range formatting, and reference-type edge cases.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::formatter`, `std::range_formatter`, `std::range_format`.
- Local helper types/aliases: `Formatter`, `MyVector`, `std`, `MyFlatMap`, `VectorFormatter`.

## Control Flow
`main()` drives the scenario by calling `test_default()`, `test_override()`, `test_outputs()`, `test_nested()`, `test_const_ref_type_mismatch()`, `test_nonblocking()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<flat_map>`, `<format>`, `<testsuite_hooks.h>`, `<vector>`, `<span>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 23; `static_assert` count: 1.
