# Research: sources/llvm-project/libcxx/test/libcxx/type_traits/is_always_bitcastable.compile.pass.cpp

## Purpose
Exhaustively checks private `std::__is_always_bitcastable` for arithmetic types, enums, pointers, member pointers, trivial classes/unions, references, and arrays.

## Important APIs/Data Structures
`<__type_traits/is_always_bitcastable.h>`, `std::__is_always_bitcastable`, `type_algorithms.h` type-list iteration, and cv/volatile variants.

## Control Flow
Generic helpers test pairs in both directions and under cv qualifications. The constexpr `test` function asserts true for same-representation cases and false for size, representation, type-identity, pointer, function pointer, and reference mismatches.

## Dependencies
Requires C++20, private type-trait header, `<climits>`, `<cstdint>`, optional `<cwchar>`, `test_macros.h`, and `type_algorithms.h`.

## Integration Points
Protects libc++'s compile-time determination of when bit-casting is representation-safe for all values.

## Risks
Assumptions depend on `CHAR_BIT`, `wchar_t` width, 128-bit integer availability, and compiler object model details.

## Test/Build Signals
Compile success means every static assertion about always-bitcastable relationships holds for the target platform.
