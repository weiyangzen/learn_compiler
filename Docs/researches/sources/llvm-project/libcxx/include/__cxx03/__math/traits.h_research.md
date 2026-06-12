# Research: sources/llvm-project/libcxx/include/__cxx03/__math/traits.h

## Purpose
Provides libc++'s C++03 internal math classification and comparison helpers in `std::__math`, backing public `<cmath>` overload sets without exposing implementation details.

## Important APIs/Data Structures
`signbit`, `isfinite`, `isinf`, `isnan`, `isnormal`, `isgreater`, `isgreaterequal`, `isless`, `islessequal`, `islessgreater`, and `isunordered` are overloaded for floating and arithmetic inputs. Integral overloads are selected with `__enable_if_t`, and binary comparisons promote operands with `__promote`.

## Control Flow
The classification wrappers dispatch to compiler builtins for floating types, use `numeric_limits` fast paths for arithmetic types without infinities, and provide integral-specific behavior such as signed `signbit(x < 0)` and unsigned `false`. Binary predicates cast both arguments to the promoted common arithmetic type before using the matching unordered-safe builtin predicate.

## Dependencies
Depends on `__config`, type traits for arithmetic/integral/signed checks, `__promote`, and `limits`; the actual predicate semantics come from compiler builtins such as `__builtin_isfinite` and `__builtin_isgreater`.

## Integration Points
Included by libc++ math headers that need implementation-layer overload resolution for C++03 `<cmath>` while keeping the public namespace surface stable.

## Risks
Correctness depends on compiler builtin availability and on promotion matching standard overload rules. Integral fallback paths must avoid treating integer values as NaN or infinity and must preserve signedness behavior for `signbit`.

## Test/Build Signals
Build signals are successful inclusion in C++03 libc++ math headers with no ambiguous overloads. Test signals include classification of finite, infinity, NaN, normal/subnormal, signed zero, signed integers, unsigned integers, and mixed arithmetic comparison cases.
