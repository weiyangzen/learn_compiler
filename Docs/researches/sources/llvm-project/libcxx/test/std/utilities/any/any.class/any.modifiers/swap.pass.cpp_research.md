# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.class/any.modifiers/swap.pass.cpp

## Purpose
This test validates the member function `std::any::swap(any&) noexcept`. It checks swapping small with small, large with large, small with large, non-empty with empty, and self-swap behavior.

## Important APIs/Data Structures
The API under test is `any::swap`. Helper types `small`, `large`, `small1`, `small2`, `large1`, and `large2` provide distinct stored types and counters. `ASSERT_NOEXCEPT`, `assertContains`, `assertEmpty`, and `LIBCPP_ASSERT` verify observable behavior.

## Control Flow
`main` checks `noexcept`, then runs empty/non-empty swaps for small and large values, pairwise swaps across same-size and mixed-size storage, and self-swap for empty, small, and large `any` objects. The template helpers verify that live counts stay stable and copies do not occur.

## Dependencies
The file includes `<any>`, `<cassert>`, `test_macros.h`, and `any_helpers.h`.

## Integration Points
Member swap is used directly and by the non-member `swap(any&, any&)` wrapper. It is also a stress point for libc++'s inline-to-heap and heap-to-inline storage manager transitions.

## Risks
Self-swap correctness can be implementation-sensitive, especially for inline storage moves. The file relies on libc++ helper counters and uses `LIBCPP_ASSERT` for an implementation-specific no-move expectation during self-swap.

## Test/Build Signals
The test is C++17-and-newer only. Passing requires `noexcept` member swap, correct value exchange, no copies, stable live counts, and preserved values after self-swap.
