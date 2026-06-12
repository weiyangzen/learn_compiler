# Research: sources/gcc/libstdc++-v3/testsuite/ext/unicode/view.cc

## Purpose
- This test targets the internal Unicode support exposed through `<format>`/`bits/unicode.h`, checking alias matching, code-point property tables, grapheme boundaries, or transcoding views depending on the file.

## Important APIs/Data Structures
- internal Unicode machinery pulled in through `<format>`
- `VERIFY(...)` assertions from `testsuite_hooks.h`
- compile-time checks via `static_assert`
- `std::__unicode::_Utf8_view`
- `std::__unicode::_Utf16_view`
- `std::__unicode::_Utf32_view`
- local test entry points/functions: `main`
- assertion expressions that compare observed values to expected stream, container, or conversion state

## Control Flow
- `main` performs the entire scenario directly, constructing test objects and triggering the checks inline.
- Helper comparison routines normalize the checks: they measure range length, compare forward iteration results, and often re-check the reverse view against the same expected sequence.
- Several scenarios are exercised in both runtime and compile-time contexts, so the same helper logic must stay `constexpr`-friendly.
- The file contains 21 `VERIFY` checks, so most behavioral validation happens through direct boolean assertions rather than golden-file output.
- It also contains 4 `static_assert` checks, which means some guarantees are validated during template instantiation or constant evaluation.

## Dependencies
- Direct headers: `<format>`, `<string_view>`, `<ranges>`, `<testsuite_hooks.h>`
- Harness directives: `// { dg-do run { target c++20 } }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.

## Integration Points
- Probes internal Unicode helpers that feed newer library features such as formatting, transcoding, and grapheme segmentation support.

## Risks
- These checks rely on exact replacement-character, segmentation, and property-table behavior; any table update or iterator semantic change can break many assertions at once.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++20 } }`
- Contains 21 runtime `VERIFY` assertions.
- Contains 4 `static_assert` checks.
- Requires C++20 support for compilation or execution.
