# Research: sources/llvm-project/libc/src/__support/CPP/cstddef.h

## Purpose
Provides libc-local equivalents for `std::byte` and byte bitwise operations.

## Important APIs/Data Structures
Defines `cpp::byte`, shift/bitwise operators, compound assignment operators, unary `~`, and `to_integer`.

## Control Flow
Operators cast through `unsigned char`, perform the bit operation, and cast back to `byte`. SFINAE restricts shift and conversion integer types.

## Dependencies
Depends on `type_traits.h` for `enable_if_t` and `is_integral_v`, plus libc macros.

## Integration Points
Used by support code that wants byte-typed storage without including hosted `<cstddef>`.

## Risks
Only byte facilities are provided; no broader `<cstddef>` replacement. Misuse with non-integral shifts is a compile-time failure.

## Test/Build Signals
CMake target `cstddef`; compile-time tests should cover operator overload constraints.
