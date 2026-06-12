# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/map.cc

## Purpose
Checks map-style range formatting for pairs and 2-tuples, including width/alignment, nested maps, and fallback sequence formatting.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::vformat`, `std::formatted_size`, `std::range_formatter`, `std::formattable`, `std::range_format`.
- Local helper types/aliases: `NotFormattable`, `Range`, `RangeT`, `V`, `Sv`, `Pt`, `Ft`, `St`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
`main()` drives the scenario by calling `test_format_string()`, `test_output()`, `test_output_c()`, `test_output_pc()`, `test_outputs()`, `test_nested()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<flat_map>`, `<format>`, `<list>`, `<map>`, `<span>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`, `<vector>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_iterators.h` provides fake iterator/range models for concept and category coverage.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
Parser tests depend on specific failure categories and, in a few places, substrings in exception messages, so diagnostics can drift independently of functionality.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 31; `static_assert` count: 2.
