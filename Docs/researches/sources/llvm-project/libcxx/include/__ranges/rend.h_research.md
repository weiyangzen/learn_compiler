# Research: sources/llvm-project/libcxx/include/__ranges/rend.h

## Purpose
Implements `ranges::rend` and `ranges::crend`, the reverse-end counterparts to `rbegin`.

## Important APIs/Data Structures
Internal concepts detect member `rend`, ADL `rend`, and fallback reverse construction. `__rend::__fn` and `__crend::__fn` are exported as inline CPOs.

## Control Flow
`ranges::rend(t)` checks member `t.rend()` producing a sentinel for `ranges::rbegin(t)`, then ADL `rend(t)`, then `make_reverse_iterator(ranges::begin(t))` for common bidirectional ranges. `crend` const-casts like `crbegin` and delegates to `ranges::rend`.

## Dependencies
Depends on `ranges::rbegin`, range access, iterator concepts, `reverse_iterator`, class-or-enum ADL gating, reference type traits, and `_LIBCPP_AUTO_CAST`.

## Integration Points
Used by reverse iteration access and any code implementing standard range reverse traversal. It pairs with `rbegin` to form valid reverse ranges.

## Risks
The sentinel type must be compatible with the selected `rbegin` result. Fallback excludes non-common sentinel ranges. Borrow restrictions are necessary for rvalue safety.

## Test/Build Signals
Available in C++20 and later. Tests should validate overload priority, member/ADL/fallback paths, `crend`, borrowed rvalues, common bidirectional fallback, and invalid deleted calls.
