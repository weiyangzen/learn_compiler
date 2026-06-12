# Research: sources/llvm-project/libcxx/include/__utility/forward_like.h

## Purpose
Implements C++23 `std::forward_like` and internal `__forward_as`, forwarding one object with the cv/ref qualifiers of another type.

## Important APIs/Data Structures
`_CopyConst`, `_OverrideRef`, `_ForwardLike`, `forward_like<T>(u)`, and `__forward_as<T, As>(u)` compute and apply the target cv/ref category.

## Control Flow
Type aliases copy constness from `T`, choose lvalue/rvalue reference based on `T&&`, and cast the argument to the resulting reference type.

## Dependencies
Uses `conditional`, `is_base_of`, `is_const`, `is_reference`, and `remove_reference`.

## Integration Points
Supports C++23 deducing-this implementations and member forwarding that should mirror a receiver category.

## Risks
The cast can expose dangling references if the input lifetime is too short. `__forward_as` requires `As` be a base of the actual object to avoid derived dispatch.

## Test/Build Signals
Compile tests should verify all cv/ref combinations, `__forward_as` base assertions, noexcept, and C++23 gating.
