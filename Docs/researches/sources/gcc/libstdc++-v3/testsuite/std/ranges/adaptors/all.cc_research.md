# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/adaptors/all.cc

## Purpose
Checks `views::all` and related `ref_view`/`owning_view` behavior, composition, SFINAE, noexcept, and P2415/LWG 3481 semantics.

## Important APIs/Data Structures
- Local helper types/aliases: `A`, `view_t`, `type`.
- Iterator/range scaffolding from `testsuite_iterators.h` is used to synthesize forward, input, random-access, or non-copyable ranges.

## Control Flow
`main()` drives the scenario by calling `test01()`, `test02()`, `test03()`, `test04()`, `test05()`, `test06()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<algorithm>`, `<array>`, `<ranges>`, `<vector>`, `<testsuite_hooks.h>`, `<testsuite_iterators.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.
- `testsuite_iterators.h` provides fake iterator/range models for concept and category coverage.

## Integration Points
This file integrates with libstdc++ view adaptor closures and iterator scaffolding, checking how composed views preserve categories, diagnostics, and cached state.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++20 mode.
- `VERIFY` count: 14; `static_assert` count: 23.
- Regression tags present: LWG 3481; Verify P2415R2 "What is a view?" changes..
