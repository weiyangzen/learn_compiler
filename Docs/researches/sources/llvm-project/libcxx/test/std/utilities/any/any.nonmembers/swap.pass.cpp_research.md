# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/swap.pass.cpp

## Purpose
This test validates non-member `swap(std::any&, std::any&)`. It confirms the overload is `noexcept` and swaps stored integer values correctly.

## Important APIs/Data Structures
The target API is `swap(any&, any&) noexcept`, found by unqualified `swap`. The test uses `std::any`, `std::any_cast<int>`, and a compile-time `noexcept` static assertion.

## Control Flow
`main` first constructs an empty `any` and statically asserts that `swap(a, a)` is `noexcept`. It then creates two `any` objects containing integers, swaps them, and asserts the values were exchanged.

## Dependencies
The file includes `<any>`, `<cassert>`, and `test_macros.h`.

## Integration Points
The file documents that non-member swap is a wrapper around `any::swap`, whose broader behavior is tested in the member swap file. It ensures ADL/unqualified lookup exposes the expected overload.

## Risks
The behavioral coverage is intentionally small and does not repeat all member-swap storage combinations. Regressions in member swap could be caught elsewhere while this file only confirms wrapper availability.

## Test/Build Signals
The file is disabled before C++17. Passing requires successful `noexcept` static assertion and runtime integer exchange.
