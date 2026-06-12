# Research: sources/llvm-project/libcxx/test/std/ranges/range.utility/range.dangling/borrowed_iterator.compile.pass.cpp

## Purpose
This compile-only test validates `std::ranges::borrowed_iterator_t<R>`. It checks that borrowed ranges expose their iterator type while non-borrowed ranges map to `std::ranges::dangling`.

## Important APIs/Data Structures
The key APIs are `std::ranges::borrowed_iterator_t`, `std::ranges::iterator_t`, `std::ranges::borrowed_range`, and `std::ranges::dangling`.

## Control Flow
The file performs type identity checks at compile time. It uses borrowed and non-borrowed range examples to select each branch.

## Dependencies
It depends on `<ranges>` and the borrowed-range concept. Local test ranges or standard views provide known borrowed behavior.

## Integration Points
This alias is used by algorithms that return a single iterator. It prevents dangling iterators when algorithms are called with non-borrowed temporaries.

## Risks
Returning iterators for non-borrowed temporaries is a lifetime bug. Conversely, returning `dangling` for valid borrowed ranges degrades algorithm usability.

## Test/Build Signals
Compilation success with all `same_as` checks passing is the expected signal. Failures identify borrowed-range or alias-selection regressions.
