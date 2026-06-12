# Research: sources/llvm-project/libcxx/include/__algorithm/iter_swap.h

## Purpose

`iter_swap.h` provides libc++'s classic `iter_swap` implementation wrapper.

## Important APIs/Data Structures

`iter_swap` dereferences both iterators and calls `std::swap(*a, *b)` with ADL-enabled swap from the included utility header. Visible declarations/signals in this header include `_ForwardIterator1`, `_ForwardIterator2`, `iter_swap`.

## Control Flow

There is no loop; the function performs one dereference pair and one swap operation.

## Dependencies

Direct dependencies are support headers `__config`, `__utility/declval.h`, `__utility/swap.h`.

## Integration Points

Iterator policy code and classic algorithms use this as the baseline swap operation outside ranges customization.

## Risks

Proxy references and ADL swap behavior are the main compatibility risks; iterators must be dereferenceable and writable.

## Test/Build Signals

Tests should cover normal iterators, proxy iterators, custom swap overloads, and constexpr/noexcept expectations from swap.
