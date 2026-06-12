# Research: sources/llvm-project/libcxx/include/__variant/monostate.h

## Purpose
Defines `std::monostate`, the empty alternative type used by `std::variant`.

## Important APIs/Data Structures
`monostate` is an empty struct; comparison operators make all monostate values equal and ordered equivalently; `hash<monostate>` returns a stable constant-like `size_t` value.

## Control Flow
Operators return fixed results: equality true, ordering equal, less/greater false, less_equal/greater_equal true. C++20 uses `strong_ordering` for spaceship.

## Dependencies
Includes comparison ordering, `size_t`, and functional hash support.

## Integration Points
Used as the first alternative in variants that need a default-constructible empty state and exposed publicly through `<variant>`.

## Risks
Comparison behavior must remain total and trivial. Hash value stability matters only within standard hash expectations, not across implementations.

## Test/Build Signals
Tests should cover default construction, all comparison operators across standard modes, hash invocability, and use as a `variant` alternative.
