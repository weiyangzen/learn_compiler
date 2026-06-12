# Research: sources/llvm-project/libcxx/include/__cxx03/__math/remainder.h

## Purpose
Provides C++03 libc++ math overloads for IEEE remainder functions `remainder` and `remquo`, keeping the overload set inside `std::__math` and forwarding to compiler builtins.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__builtin_remainderf`, `remainder`, `__builtin_remainder`, `__builtin_remainderl`, `type`, `remquo`, `__builtin_remquof`, `__builtin_remquo`, `__builtin_remquol`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
The overload set supplies floating entry points that call `__builtin_*` forms. Integral or mixed arithmetic templates are constrained with libc++ type traits, promote arguments when needed, and delegate to the selected floating overload.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__type_traits/enable_if.h>`, `<__cxx03/__type_traits/is_arithmetic.h>`, `<__cxx03/__type_traits/is_same.h>`, `<__cxx03/__type_traits/promote.h>`, `<__cxx03/limits>`.

## Integration Points
Included by higher-level `<cmath>` assembly headers to provide libc++ internal math overloads that are later surfaced as standard functions.

## Risks
Overload resolution and promotion are the main risks. Floating edge cases such as NaN, infinity, signed zero, errno, and floating-point exceptions inherit builtin/runtime behavior, so tests must cover both type selection and numerical edge cases.

## Test/Build Signals
Compile the header in C++03 mode and exercise overloads for `float`, `double`, `long double`, integral, and mixed arithmetic arguments.
