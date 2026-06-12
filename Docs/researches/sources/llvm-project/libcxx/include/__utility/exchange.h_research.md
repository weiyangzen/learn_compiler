# Research: sources/llvm-project/libcxx/include/__utility/exchange.h

## Purpose
Implements C++14 `std::exchange`, replacing an object value while returning its old value.

## Important APIs/Data Structures
`exchange(T& obj, U&& new_value = U())` returns the old `T` and assigns the forwarded new value.

## Control Flow
The function move-constructs a temporary from `obj`, assigns `new_value` into `obj`, then returns the saved old value.

## Dependencies
Uses `move` and `forward` through included utility support plus `__config`.

## Integration Points
Public `<utility>` helper used throughout libc++ for state transitions and move operations.

## Risks
Exception behavior depends on move construction and assignment of `T`. Self-referential new values follow normal assignment rules.

## Test/Build Signals
Runtime/constexpr tests should cover move-only types, default new value, noexcept/constexpr mode gates, and assignment side effects.
