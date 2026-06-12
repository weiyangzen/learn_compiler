# Research: sources/llvm-project/libcxx/include/__random/is_valid.h

## Purpose
Defines internal validation traits for random distribution template arguments and uniform random bit generators.

## Important APIs/Data Structures
Important traits are `__libcpp_random_is_valid_realtype`, `__libcpp_random_is_valid_inttype`, and `__libcpp_random_is_valid_urng`. They whitelist real and integer result types and validate URNG result type/signature requirements.

## Control Flow
There is no runtime control flow. Template specializations and SFINAE determine whether a type is accepted. The URNG trait requires unsigned `result_type` and `decltype(g())` matching that result type.

## Dependencies
Depends on type traits, `declval`, and `<cstdint>`. It conditionally enables 128-bit integer extensions.

## Integration Points
Distribution headers use these traits in `static_assert`s and generation functions to enforce standard type requirements.

## Risks
The integer trait includes libc++ extensions such as `int8_t`, `uint8_t`, and optional 128-bit types. Distribution support for signed tiny types can still have runtime overflow-sensitive algorithms.

## Test/Build Signals
Compile tests should cover allowed/disallowed real and integer types, signed URNG rejection, mismatched call result rejection, and 128-bit conditional support.
