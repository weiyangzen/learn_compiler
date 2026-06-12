# Research: sources/llvm-project/libcxx/include/__iterator/size.h

## Purpose
Provides `std::size` and `std::ssize` overloads for containers and arrays.

## Important APIs/Data Structures
Defines `size(const Container&)`, array `size(T (&)[N])`, and C++20 `ssize` overloads returning signed sizes for containers and arrays.

## Control Flow
Container size calls `.size()`, array size returns the compile-time extent, and `ssize` casts to a common signed type large enough for the result.

## Dependencies
Uses ptrdiff_t, size_t, common_type, make_signed, and noexcept support. Observed includes in this header: `__config`, `__cstddef/ptrdiff_t.h`, `__cstddef/size_t.h`, `__type_traits/common_type.h`, `__type_traits/make_signed.h`. Feature/availability gates observed: C++20, C++17.

## Integration Points
Part of standard range access utilities and used by generic code needing size without full ranges.

## Risks
Signed conversion in `ssize` must avoid narrowing; diagnostics are suppressed around intentional sign conversion. Noexcept should match container `.size()`.

## Test/Build Signals
Cover containers with different unsigned size types, arrays, C++20 ssize return type and value, constexpr use, and noexcept propagation.
