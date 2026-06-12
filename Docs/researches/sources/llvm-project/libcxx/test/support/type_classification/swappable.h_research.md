# Research: sources/llvm-project/libcxx/test/support/type_classification/swappable.h

## Purpose
Defines ADL swappable types with different value-category and noexcept properties for std::ranges::swap tests.

## Important APIs/Data Structures
lvalue_adl_swappable, lvalue_rvalue_adl_swappable, rvalue_lvalue_adl_swappable, rvalue_adl_swappable, non_move_constructible_adl_swappable, non_move_assignable_adl_swappable, throwable_adl_swappable.

## Control Flow
Each class stores an int and a self pointer used by equality to verify object identity after swap/copy/move. Friend swap overloads target specific lvalue/rvalue combinations and either noexcept or throwing behavior.

## Dependencies
Depends on <concepts> and std::ranges::swap availability.

## Integration Points
Integrated into swappable, swappable_with, ranges::swap, and noexcept tests to prove ADL lookup and value-category handling.

## Risks
The self-pointer invariant is subtle; changes to copy/move assignment can break equality semantics. Some class names intentionally do not exactly match their operation definitions and should be interpreted via the declared members.

## Test/Build Signals
Runtime constexpr-capable equality and compile-time concept checks expose failures.
