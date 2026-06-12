# Research: sources/llvm-project/libcxx/include/__cxx03/__math/trigonometric_functions.h

## Purpose
Defines libc++'s internal C++03 trigonometric wrappers for cosine, sine, and tangent in `std::__math`.

## Important APIs/Data Structures
`cos`, `sin`, and `tan` have overloads for `float`, `double`, `long double`, and integral arguments. Integral overloads return `double` after converting through the double builtin path.

## Control Flow
Overload resolution selects the exact floating overload or an `enable_if` integral overload. Each function immediately forwards to the compiler builtin for the selected precision: `__builtin_cosf`, `__builtin_cos`, `__builtin_cosl`, and the analogous sine/tangent builtins.

## Dependencies
Depends on `__config`, `enable_if`, and `is_integral`; runtime behavior is delegated to compiler/libm builtin implementations.

## Integration Points
Used by C++03 `<cmath>` implementation headers to provide a small internal overload layer that public math functions can re-export or wrap.

## Risks
Integral inputs intentionally use the `double` overload, so very large integers follow double conversion behavior. Platform libm and compiler builtin differences control range reduction, errno, floating exceptions, and special-value behavior.

## Test/Build Signals
Build signals are unambiguous overload selection for all arithmetic arguments. Test signals include exact overload return types, integer promotion to `double`, ordinary angles, large arguments, infinities, NaNs, and signed zeros.
