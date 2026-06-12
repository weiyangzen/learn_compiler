# Research: sources/llvm-project/libcxx/include/__algorithm/rotate_copy.h

## Purpose
Implements `std::rotate_copy`, copying a logically rotated range to an output iterator without modifying the input.

## Important APIs/Data Structures
Defines only the public template `rotate_copy(first, middle, last, result)`. The important API contract is that it returns the output iterator advanced past the copied elements.

## Control Flow
The implementation copies `[middle,last)` to `result`, then copies `[first,middle)` to the output returned from the first copy. The final output from the second `std::copy` is returned.

## Dependencies
Depends on `__algorithm/copy.h` and libc++ configuration macros.

## Integration Points
This is the `<algorithm>` surface for non-mutating rotation and relies entirely on libc++'s `copy` implementation for iterator category, constexpr, and output iterator behavior.

## Risks
The main risks are overlapping input/output assumptions inherited from `copy`, preserving the exact copy order, and returning the final output iterator. Since it is a thin wrapper, regressions usually come from signature, constexpr, or include changes.

## Test/Build Signals
Tests should exercise empty halves, full empty range, output iterator advancement, constexpr use in C++20 and later, and input/output iterator combinations accepted by `std::copy`.
