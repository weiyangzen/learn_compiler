# Research: sources/gcc/libstdc++-v3/src/c++98/math_stubs_long_double.cc

## Purpose
This file supplies fallback `extern "C"` long-double math functions for targets lacking native `long double` C math APIs.

## Important APIs/Data Structures
- Fallbacks for `fabsl`, `acosl`, `asinl`, `atanl`, `atan2l`, `ceill`, `cosl`, `coshl`, `expl`, `floorl`, `fmodl`, `frexpl`, `sqrtl`, `hypotl`, `ldexpl`, `logl`, `log10l`, `modfl`, `powl`, `sinl`, `sinhl`, `tanl`, `tanhl`

## Control Flow
As with the float stubs, each function is compiled only if the target lacks the native API. Most wrappers downcast to `double`, call the corresponding double-precision function, and return the result as `long double`. `hypotl` uses a scaled computation; `modfl` uses temporary `double` storage.

## Dependencies
- `<cmath>`
- `_GLIBCXX_HAVE_*L` feature macros

## Integration Points
- Gives libstdc++ and dependent code a predictable long-double symbol set even on incomplete C libraries.

## Risks
- Precision loss is more severe than in the float stubs because every operation routes through `double`.
- The fallback is functional but not semantically equivalent to a true `long double` implementation on extended-precision targets.

## Test/Build Signals
- Configure-time feature macros determine whether these stubs are built.
- Validation should focus on availability and acceptable degradation rather than strict bit-for-bit parity with native long-double libc functions.
