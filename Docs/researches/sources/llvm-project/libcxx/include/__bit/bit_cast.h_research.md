# Research: sources/llvm-project/libcxx/include/__bit/bit_cast.h

## Purpose

Provides libc++'s internal and public `bit_cast` implementation for trivially-copyable, same-size object representation casts.

## Important APIs and Data Structures

Defines internal `std::__bit_cast<_ToType>(_FromType const&)` and, in C++20 and later, public `std::bit_cast<_ToType, _FromType>`. Constraints require equal size and trivially copyable source and destination types.

## Control Flow

Both functions are constexpr wrappers over `__builtin_bit_cast`, so there is no byte-copy loop or aliasing-sensitive user code. The public API is hidden behind `_LIBCPP_STD_VER >= 20`, while the internal helper is available outside C++03.

## Dependencies

Depends on `<__type_traits/is_trivially_copyable.h>` and compiler support for `__builtin_bit_cast`, plus standard libc++ config macros.

## Integration Points

Feeds `<bit>` and any internals that need representation-preserving conversion without violating aliasing rules.

## Risks

The builtin and constraints must agree with standard rules; relaxing trivial-copyability or size checks would expose undefined behavior or nonportable ABI assumptions.

## Test/Build Signals

Build with C++20 public API tests and pre-C++20 internal-use tests. Conformance tests should cover constexpr use, rejected size mismatches, and non-trivially-copyable types.
