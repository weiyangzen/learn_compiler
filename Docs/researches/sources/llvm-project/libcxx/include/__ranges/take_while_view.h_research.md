# Research: sources/llvm-project/libcxx/include/__ranges/take_while_view.h

## Purpose
Implements `std::ranges::take_while_view` and `views::take_while`, yielding elements until a predicate first fails.

## Important APIs/Data Structures
`take_while_view<_View, _Pred>` stores the base view and predicate in `__movable_box`. A nested `__sentinel` stores the base end and a pointer to the predicate.

## Control Flow
`begin()` returns the base begin. `end()` returns a sentinel that compares equal when the iterator reaches the base end or invoking the predicate on `*it` returns false. Const overloads require the predicate to work with const-view iterators.

## Dependencies
Uses `std::invoke`, indirect unary predicate concepts, `__movable_box`, range access/concepts, `views::all`, `view_interface`, and range adaptor closure support.

## Integration Points
`views::take_while` supports direct call and pipeable partial application. CTAD adapts arbitrary ranges through `views::all_t`.

## Risks
The sentinel stores a raw predicate pointer, so it is tied to the parent view lifetime. Predicate side effects happen during end comparison, which is expected but important for tests. Empty predicate storage relies on `__movable_box`.

## Test/Build Signals
Available in C++20 and later. Tests should cover predicate stop behavior, immediate stop, full pass, const overloads, move-only predicates in C++23 behavior through `__movable_box`, and pipeline syntax.
