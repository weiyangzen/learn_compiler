# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/adaptors.cc

## Purpose
Exercises range-formatting support for container adaptors such as `queue` and `priority_queue`, including character containers and formattability constraints.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::vformat`, `std::formatter`, `std::format_kind`, `std::formattable`, `std::range_format`, `std::queue`, `std::priority_queue`.
- Local helper types/aliases: `Adaptor`, `NoFormat`, `MutFormat`, `std`, `NotFormattableCont`.

## Control Flow
`main()` drives the scenario by calling `test_format_string()`, `test_output()`, `test_adaptor()`, `test_compare()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<format>`, `<queue>`, `<stack>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 14; `static_assert` count: 10.
