# Research: sources/llvm-project/libcxx/include/__expected/unexpect.h

## Purpose
This header defines the tag used to construct an `expected` object in its error state.

## Important APIs/Data Structures
It defines `std::unexpect_t` with an explicit default constructor and the inline constexpr object `std::unexpect`.

## Control Flow
The declarations are enabled only for C++23 and later. There is no runtime logic; overload selection is the primary behavior.

## Dependencies
It depends only on libc++ configuration.

## Integration Points
`expected<T,E>` constructors and internal storage constructors use `unexpect_t` to select error construction. `unexpected<E>` is the object wrapper, while `unexpect` is the construction tag.

## Risks
The constructor is explicit to avoid accidental tag creation. Availability must match the public `<expected>` feature gating.

## Test/Build Signals
Compile tests should verify C++23 availability, `inline constexpr` object identity across translation units, and constructor overload selection for `expected(unexpect, args...)`.
