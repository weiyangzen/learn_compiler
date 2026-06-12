# Research: sources/llvm-project/libcxx/include/__type_traits/rank.h

## Purpose
Implements `std::rank`, reporting the number of array dimensions in a type.

## Important APIs/Data Structures
`rank<T>` derives from `integral_constant<size_t, N>`; `rank_v<T>` is the C++17 variable template. It uses `__array_rank` when available, otherwise recursive specializations for `T[]` and `T[N]`.

## Control Flow
The fallback recurses through array extents, incrementing one level at a time until a non-array base type is reached.

## Dependencies
Includes `size_t`, `integral_constant`, and `__config`.

## Integration Points
Part of public `<type_traits>` and used by array-aware library internals.

## Risks
Compiler builtin and fallback paths must agree for unknown-bound and known-bound arrays. References to arrays should report zero because references are not array types.

## Test/Build Signals
Static assertions should cover scalar, one-dimensional, multidimensional, unknown-bound, cv-qualified arrays, and `rank_v`.
