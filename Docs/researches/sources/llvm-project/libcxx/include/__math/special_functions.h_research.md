# Research: sources/llvm-project/libcxx/include/__math/special_functions.h

## Purpose
Implements the C++ special math function `hermite` and suffix aliases for libc++.

## Important APIs/Data Structures
Defines helper `std::__hermite(unsigned, _Real)`, overloads `hermite` for `double`, `float`, `long double`, `hermitef`, `hermitel`, and integral argument overloads returning `double`.

## Control Flow
The helper handles base cases for low order Hermite polynomials, then iterates the recurrence with running values. It uses sign/copy operations and numeric limits to handle very large orders or overflow-oriented cases.

## Dependencies
Depends on `__math/copysign.h`, `__math/traits.h`, integral traits, and `<limits>`.

## Integration Points
Part of libc++'s special mathematical functions surface when enabled by the standard mode and library configuration.

## Risks
Recurrence stability and overflow behavior are the main concerns. Special functions have many edge cases around signed zero, infinity, NaN, and high polynomial order.

## Test/Build Signals
Tests should compare low-order closed forms, recurrence results, suffix overloads, integral argument overloads, large order behavior, and special floating inputs.
