# Research: sources/llvm-project/libcxx/include/__random/uniform_random_bit_generator.h

## Purpose
Defines the C++20 `std::uniform_random_bit_generator` concept, the standard concept for URNG-compatible generator types.

## Important APIs/Data Structures
The concept requires `invocable<_Gen&>`, an unsigned integral invoke result, `min()` and `max()` returning that same type, and a compile-time `min() < max()` condition.

## Control Flow
There is no runtime control flow. The concept is evaluated during template constraint checking when `_LIBCPP_STD_VER >= 20`.

## Dependencies
Uses concepts for arithmetic, invocable, and same-as, plus `invoke_result_t` and `bool_constant`.

## Integration Points
Used by modern constrained random APIs and tests as the public C++20 expression of the URNG requirements. Older random distribution internals in this subset still use libc++'s `__libcpp_random_is_valid_urng` static assertions.

## Risks
The `bool_constant<(_Gen::min() < _Gen::max())>` expression requires `min` and `max` to be constant expressions. Types with syntactically valid but non-constexpr bounds fail this concept as intended by the standard.

## Test/Build Signals
Compile-time tests should check accepted engines, rejected signed-return generators, rejected missing `min` or `max`, wrong return types, and `min >= max`.
