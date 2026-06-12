# Research: sources/gcc/libstdc++-v3/testsuite/ext/unicode/properties.cc

## Purpose
- This test targets the internal Unicode support exposed through `<format>`/`bits/unicode.h`, checking alias matching, code-point property tables, grapheme boundaries, or transcoding views depending on the file.

## Important APIs/Data Structures
- internal Unicode machinery pulled in through `<format>`
- compile-time checks via `static_assert`

## Control Flow
- The file is compile- or link-oriented and relies on declarations/instantiations in namespace scope rather than a runtime driver.
- Several scenarios are exercised in both runtime and compile-time contexts, so the same helper logic must stay `constexpr`-friendly.
- It also contains 87 `static_assert` checks, which means some guarantees are validated during template instantiation or constant evaluation.

## Dependencies
- Direct headers: `<format>`, `<string_view>`, `<ranges>`, `<testsuite_hooks.h>`
- Harness directives: `// { dg-do compile { target c++20 } }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.

## Integration Points
- Probes internal Unicode helpers that feed newer library features such as formatting, transcoding, and grapheme segmentation support.

## Risks
- These checks rely on exact replacement-character, segmentation, and property-table behavior; any table update or iterator semantic change can break many assertions at once.

## Test/Build Signals
- Primary mode: `// { dg-do compile { target c++20 } }`
- Contains 87 `static_assert` checks.
- Requires C++20 support for compilation or execution.
