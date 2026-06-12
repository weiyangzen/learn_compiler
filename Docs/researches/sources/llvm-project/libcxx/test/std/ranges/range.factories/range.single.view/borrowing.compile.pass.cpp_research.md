# Research: sources/llvm-project/libcxx/test/std/ranges/range.factories/range.single.view/borrowing.compile.pass.cpp

## Purpose
Tests borrowing.compile.pass.cpp for `std::ranges::single_view` and `std::views::single`, covering the public range/view API shape and conformance details selected by the file. This is a compile-only conformance check.

Source synopsis cues: `single_view does not specialize enable_borrowed_range`.

## Important APIs/Data Structures
Important APIs and data structures observed in the file: `single_view`, `std::ranges::borrowed_range`. Local helpers/functions: None in this file.. Local types/templates: None in this file.. Includes: `<ranges>`, `"test_range.h"`.

## Control Flow
The file is organized around top-level compile-time declarations and assertions. It builds representative views/iterators, applies the operation under test, and validates with 4 `static_assert` checks and 4 runtime assertions. Test blocks are small and independent, so failures localize to one overload or concept case.

## Dependencies
Standard/library headers: `<ranges>`; Local test headers: `"test_range.h"`.

## Integration Points
This file participates as a libc++ compile-only `*.compile.pass.cpp` test, and is gated by `UNSUPPORTED: c++03, c++11, c++14, c++17`, and integrates with single-element view factory coverage.

## Risks
main risk is loss of standard conformance through overly broad or overly narrow constraints.

## Test/Build Signals
`UNSUPPORTED: c++03, c++11, c++14, c++17`; contains 4 runtime `assert` checks; contains 4 `static_assert` checks; compile-only test file name.

Report kind: `compile-only`. Source size: 20 lines. This report was derived only from the listed source file.
