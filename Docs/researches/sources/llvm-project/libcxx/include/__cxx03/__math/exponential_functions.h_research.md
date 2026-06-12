# Research: sources/llvm-project/libcxx/include/__cxx03/__math/exponential_functions.h

## Purpose
Provides C++03 libc++ math overloads for exponential helpers such as `exp`, `exp2`, `expm1`, `frexp`, `ldexp`, and scaling overloads, keeping the overload set inside `std::__math` and forwarding to compiler builtins.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__builtin_expf`, `exp`, `__builtin_exp`, `__builtin_expl`, `__builtin_frexpf`, `frexp`, `__builtin_frexp`, `__builtin_frexpl`, `__builtin_ldexpf`, `ldexp`, `__builtin_ldexp`, `__builtin_ldexpl`, `__builtin_exp2f`, `exp2`, `__builtin_exp2`, `__builtin_exp2l`, `__builtin_expm1f`, `expm1`, `__builtin_expm1`, `__builtin_expm1l`, `__builtin_scalblnf`, `scalbln`, `__builtin_scalbln`, `__builtin_scalblnl`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
The overload set supplies floating entry points that call `__builtin_*` forms. Integral or mixed arithmetic templates are constrained with libc++ type traits, promote arguments when needed, and delegate to the selected floating overload.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_arithmetic.h>`, `<__cxx03/__type_traits/is_integral.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/promote.h>`.

## Integration Points
Included by higher-level `<cmath>` assembly headers to provide libc++ internal math overloads that are later surfaced as standard functions.

## Risks
Overload resolution and promotion are the main risks. Floating edge cases such as NaN, infinity, signed zero, errno, and floating-point exceptions inherit builtin/runtime behavior, so tests must cover both type selection and numerical edge cases.

## Test/Build Signals
Compile the header in C++03 mode and exercise overloads for `float`, `double`, `long double`, integral, and mixed arithmetic arguments.
