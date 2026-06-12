# Research: sources/llvm-project/libcxx/test/std/ranges/range.adaptors/range.zip/iterator/decrement.pass.cpp

## Purpose
Tests the iterator decrement.pass.cpp surface for `std::ranges::zip_view`, focusing on the specified iterator operation, associated constraints, and observable results. It exercises runtime and `constexpr` behavior with assertions.

Source synopsis cues: `constexpr iterator& operator--() requires all-bidirectional<Const, Views...>;`; `constexpr iterator operator--(int) requires all-bidirectional<Const, Views...>;`.

## Important APIs/Data Structures
Important APIs and data structures observed in the file: `zip_view`, `views::iota`, `begin()`, `end()`, `operator--`, `operator-`, `sentinel`, `iterator`. Local helpers/functions: `test`, `main`. Local types/templates: `NonBidi`, `Iter`, `iterator`. Includes: `<array>`, `<cassert>`, `<ranges>`, `<tuple>`, `"../../range_adaptor_types.h"`.

## Control Flow
The file is organized around a `constexpr bool test()` body, `main()` dispatch. It builds representative views/iterators, applies the operation under test, and validates with 6 `static_assert` checks and 17 runtime assertions. Test blocks are small and independent, so failures localize to one overload or concept case.

## Dependencies
Standard/library headers: `<array>`, `<cassert>`, `<ranges>`, `<tuple>`; Local test headers: `"../../range_adaptor_types.h"`.

## Integration Points
This file participates as a libc++ runtime/constexpr `*.pass.cpp` test, and is gated by `UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`, and integrates with C++23 ranges zip_view coverage and the local range adaptor fixture matrix.

## Risks
const/non-const overload drift can silently change return types or simple-view behavior; sized and distance calculations are sensitive to signedness, common-range selection, and shortest-range rules; sentinel/iterator interoperability depends on constrained constructors and equality/difference overload visibility.

## Test/Build Signals
`UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`; uses `constexpr bool test()`; requires constant-evaluation success via `static_assert(test())`; contains 17 runtime `assert` checks; contains 6 `static_assert` checks; runtime pass test file name.

Report kind: `runtime/constexpr`. Source size: 94 lines. This report was derived only from the listed source file.
