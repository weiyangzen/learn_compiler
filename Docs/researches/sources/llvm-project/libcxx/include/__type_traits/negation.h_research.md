# Research: sources/llvm-project/libcxx/include/__type_traits/negation.h

## Purpose
Implements the logical negation trait used by C++17 type-trait composition.

## Important APIs/Data Structures
Internal `_Not<Pred>` derives from `_BoolConstant<!Pred::value>`; public `negation<T>` and `negation_v<T>` expose the standard API.

## Control Flow
Instantiation reads `Pred::value` and flips it at compile time. No short-circuiting is involved beyond the caller selecting when to instantiate.

## Dependencies
Includes `integral_constant.h` and `__config`.

## Integration Points
Used by constraints and public `<type_traits>` composition helpers.

## Risks
The predicate must provide a valid `value`; otherwise substitution can fail where the caller instantiates it. This is expected standard behavior.

## Test/Build Signals
Static assertions should cover true/false predicate types and variable template availability in C++17 and newer.
