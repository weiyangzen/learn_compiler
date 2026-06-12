# Research: sources/llvm-project/libcxx/test/support/type_classification/movable.h

## Purpose
Defines edge-case types for move construction and move assignment trait testing.

## Important APIs/Data Structures
Types with const/volatile/reference/array/function members, cpp03_friendly, cv-qualified move constructors, multi-parameter move constructors, mutable-copy-only type, cv-qualified move assignment variants, and deleted_assignment_from_const_rvalue.

## Control Flow
Control flow is purely type declaration. The overload and member shapes exercise standard rules for implicitly generated and user-declared move operations.

## Dependencies
No external library dependency beyond core language declarations; included by copyable.h.

## Integration Points
Integrated into type trait and concept tests for movable, assignable_from, constructible_from, and C++03 compatibility edge cases.

## Risks
Many functions are declared but undefined, so accidental evaluated use links poorly. Some names intentionally contain nonstandard move forms that should not be simplified.

## Test/Build Signals
Compile-time static_asserts in downstream tests are the primary signal.
