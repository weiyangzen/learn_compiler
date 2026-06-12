# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.modifiers/swap.pass.cpp

## Purpose
This test validates `std::basic_string_view::swap(basic_string_view&) noexcept`. It checks that swapping exchanges pointer and size state with an empty view.

## Important APIs/Data Structures
The templated `test<CharT>` uses `std::basic_string_view<CharT>`, `size()`, `data()`, and the member `swap`. The constexpr helper constructs two views over the same data with different lengths and returns the post-swap size.

## Control Flow
For each literal, the test creates a populated view and an empty view, verifies their initial state, swaps them, and verifies the populated state moved to the second view. `main` runs supported character types and constexpr size checks.

## Dependencies
Dependencies are `<cassert>`, `<cstddef>`, `<string_view>`, and `test_macros.h`.

## Integration Points
This modifier test checks the lightweight handle semantics of string_view and supports code relying on noexcept swapping.

## Risks
Regressions include swapping only size or only data, mishandling empty views, or losing constexpr/noexcept-compatible behavior.

## Test/Build Signals
The `.pass.cpp` passes through runtime assertions and constexpr `static_assert`s in enabled modes.
