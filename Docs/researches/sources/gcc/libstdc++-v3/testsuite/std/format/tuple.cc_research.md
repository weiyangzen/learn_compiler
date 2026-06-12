# Research: sources/gcc/libstdc++-v3/testsuite/std/format/tuple.cc

## Purpose
Checks tuple and pair formatting grammar, custom tuple-like formatter customization, nested formatting, padding, and non-locking optimization exclusions.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::vformat`, `std::formatted_size`, `std::formatter`, `std::formattable`.
- Local helper types/aliases: `NotFormattable`, `PairT`, `MyPair`, `std`, `Custom`, `Sv`, `Str`, `Ft`, `St`.

## Control Flow
Control flow is helper-driven: the file builds compile-time or runtime scenarios through small `test*` functions and uses assertions as the terminal observation points.

## Dependencies
- Headers: `<format>`, `<string>`, `<testsuite_hooks.h>`, `<tuple>`, `<utility>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 57; `static_assert` count: 8.
