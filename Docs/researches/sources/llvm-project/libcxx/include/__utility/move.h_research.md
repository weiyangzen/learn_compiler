# Research: sources/llvm-project/libcxx/include/__utility/move.h

## Purpose
Implements `std::move` and `std::move_if_noexcept`.

## Important APIs/Data Structures
`move(T&&)` casts to `remove_reference_t<T>&&`; `__move_if_noexcept_result_t<T>` selects `const T&` when moving may throw and copying is available; `move_if_noexcept(T&)` returns the selected category.

## Control Flow
`move` is a pure cast. `move_if_noexcept` uses type traits at compile time to decide whether to expose an rvalue or const lvalue.

## Dependencies
Uses `remove_reference`, `conditional`, move/copy constructibility traits, and `__config`.

## Integration Points
Core public `<utility>` functionality used throughout containers, algorithms, and exception-safe relocation paths.

## Risks
`move` does not move by itself; callers must avoid using moved-from assumptions incorrectly. `move_if_noexcept` policy is critical for vector growth exception guarantees.

## Test/Build Signals
Compile/runtime tests should cover value category, noexcept, throwing-move/copyable types, move-only types, and constexpr gates.
