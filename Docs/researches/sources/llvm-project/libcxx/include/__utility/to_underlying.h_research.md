# Research: sources/llvm-project/libcxx/include/__utility/to_underlying.h

## Purpose
Implements enum-to-underlying conversion helpers.

## Important APIs/Data Structures
Internal `__to_underlying(T)` and C++23 public `to_underlying(T)` cast an enum value to `__underlying_type_t<T>`/`underlying_type_t<T>`.

## Control Flow
The functions perform a single `static_cast` and return the integral underlying value.

## Dependencies
Depends on `underlying_type.h` and `__config`.

## Integration Points
Public `<utility>` C++23 helper and internal convenience for enum-backed implementations.

## Risks
Only enum types should be used; non-enum misuse fails through `underlying_type`. Signedness and width are exactly the enum underlying type.

## Test/Build Signals
Compile/runtime tests should cover scoped and unscoped enums, fixed underlying types, negative values, noexcept, constexpr, and C++23 visibility.
