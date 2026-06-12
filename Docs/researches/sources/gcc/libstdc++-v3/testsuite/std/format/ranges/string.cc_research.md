# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/string.cc

## Purpose
Validates the core format-string parser for `{fmt}` grammar, width/precision rules, indexing modes, and two parser bug regressions.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::vformat`, `std::formatted_size`, `std::range_formatter`, `std::formattable`, `std::range_format`.
- Local helper types/aliases: `cstr_view`, `sentinel`, `V`, `CharT`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
Control flow is helper-driven: the file builds compile-time or runtime scenarios through small `test*` functions and uses assertions as the terminal observation points.

## Dependencies
- Headers: `<format>`, `<forward_list>`, `<span>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<vector>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_iterators.h` provides fake iterator/range models for concept and category coverage.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 73; `static_assert` count: 2.
