# Research: sources/llvm-project/libcxx/include/__math/logarithms.h

## Purpose
Provides internal overloads for logarithmic functions used by libc++ `<cmath>`.

## Important APIs/Data Structures
Defines overloads for `log`, `log10`, `ilogb`, `log1p`, `log2`, and `logb` across `float`, `double`, `long double`, plus integral overloads returning `double` except `ilogb`, which returns `int`.

## Control Flow
All functions are thin wrappers around compiler builtins. Integral overloads are SFINAE-enabled and dispatch to the `double` builtin variant.

## Dependencies
Uses `__config`, `enable_if`, and `is_integral`.

## Integration Points
Feeds public `<cmath>` names while insulating libc++ from platform macro/function declaration differences.

## Risks
Domain and exceptional behavior come from compiler/library builtins. `ilogb` has special return values for zero, infinity, and NaN, so builtin compatibility matters.

## Test/Build Signals
Build tests should cover overload visibility and return types. Numeric tests should include zero, negative values, one, infinities, NaNs, subnormals, and integral arguments.
