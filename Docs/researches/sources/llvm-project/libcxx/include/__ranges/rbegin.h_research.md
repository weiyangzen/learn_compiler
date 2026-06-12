# Research: sources/llvm-project/libcxx/include/__ranges/rbegin.h

## Purpose
Implements the `ranges::rbegin` and `ranges::crbegin` customization point objects.

## Important APIs/Data Structures
Internal concepts select member `rbegin`, unqualified ADL `rbegin`, or reverse-iterator fallback. `__rbegin::__fn` and `__crbegin::__fn` are exported as inline CPO objects.

## Control Flow
`ranges::rbegin(t)` first calls `t.rbegin()` when borrow and iterator constraints hold, then ADL `rbegin(t)`, then `make_reverse_iterator(ranges::end(t))` when begin/end are common and bidirectional. `crbegin` casts the argument to const lvalue or const rvalue and delegates to `ranges::rbegin`.

## Dependencies
Uses borrow checks from range access, iterator concepts, `reverse_iterator`, `make_reverse_iterator`, class-or-enum constraints for ADL, and `_LIBCPP_AUTO_CAST`.

## Integration Points
Consumed by reverse range access and `rend`. It is part of the standard ranges access CPO set used by views and algorithms.

## Risks
Borrowing checks prevent dangling on rvalues but can make overload availability non-obvious. ADL participation is restricted to class/enum types. Fallback requires common begin/end, excluding sentinel-only bidirectional ranges.

## Test/Build Signals
Available in C++20 and later. Tests should cover priority ordering, borrowed rvalues, member and ADL overloads, fallback reverse iterator construction, deleted invalid overloads, and `crbegin` const casting.
