# Research: sources/llvm-project/libcxx/include/__type_traits/promote.h

## Purpose
Computes the common promoted arithmetic type for libc++ math-style overloads.

## Important APIs/Data Structures
Overloaded declarations of `__promote_impl` map arithmetic categories to `float`, `double`, or `long double`; `__promote_t<Args...>` folds the promoted results.

## Control Flow
Each argument is value-initialized in unevaluated context, passed to the overload set, and the fold expression adds the promoted results to derive the final type. `enable_if` requires every argument to be arithmetic.

## Dependencies
Uses `enable_if`, `is_arithmetic`, and optional 128-bit support macros.

## Integration Points
Supports `<cmath>` and numeric overload selection where mixed arithmetic arguments need standard promotion.

## Risks
The alias relies on default construction in unevaluated context and arithmetic-only inputs. Non-arithmetic types should be rejected cleanly.

## Test/Build Signals
Compile-time tests should check integral-to-double promotion, float preservation in single-arg cases, long-double dominance, mixed packs, and non-arithmetic SFINAE.
