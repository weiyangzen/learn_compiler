# Research: sources/llvm-project/libcxx/include/__math/traits.h

## Purpose
Provides classification and comparison predicates used by libc++ math wrappers and public `<cmath>` APIs.

## Important APIs/Data Structures
Defines `signbit`, `isfinite`, `isinf`, `isnan`, `isnormal`, `isgreater`, `isgreaterequal`, `isless`, `islessequal`, `islessgreater`, and `isunordered` overloads/templates. It has C++20 constrained forms and earlier SFINAE forms.

## Control Flow
Floating predicates call compiler builtins; integral overloads return fixed results where classification is known. Comparison predicates promote arithmetic inputs and use builtin unordered-aware comparisons.

## Dependencies
Uses `__config`, arithmetic/integral enablement, and promotion traits.

## Integration Points
Consumed by special math functions and public `<cmath>` classification macros/functions. It centralizes workaround logic for overload conflicts with platform C declarations.

## Risks
Classification functions must preserve NaN, infinity, signed-zero, and integral semantics. The conditional C++20 `requires` path must remain equivalent to older SFINAE paths.

## Test/Build Signals
Tests should exercise every predicate for finite values, zeros, subnormals, infinities, quiet/signaling NaNs, integers, mixed arithmetic comparisons, and language-mode differences.
