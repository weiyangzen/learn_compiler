# Research: sources/gcc/libstdc++-v3/src/c++98/math_stubs_float.cc

## Purpose
This file supplies fallback `extern "C"` float math functions for targets whose C library lacks native `float`-specific entry points.

## Important APIs/Data Structures
- Fallback definitions for functions such as `fabsf`, `acosf`, `asinf`, `atanf`, `atan2f`, `ceilf`, `cosf`, `expf`, `floorf`, `fmodf`, `frexpf`, `sqrtf`, `hypotf`, `ldexpf`, `logf`, `log10f`, `modff`, `powf`, `sinf`, `sinhf`, `tanf`, `tanhf`

## Control Flow
Each function is conditionally compiled only if the corresponding `_GLIBCXX_HAVE_*F` macro is absent. Most wrappers cast to `double`, call the double-precision C math function, and cast back to `float`. `hypotf` uses a simple scaling algorithm to reduce overflow/underflow risk, and `modff` uses a temporary `double` integer-part output.

## Dependencies
- `<cmath>`
- Target feature macros like `_GLIBCXX_HAVE_FABSF`

## Integration Points
- Fills gaps in platform libc support so higher-level libstdc++ code can assume these float C APIs exist.
- Exported with C linkage for compatibility with C math naming expectations.

## Risks
- The file explicitly calls the implementations “crude approximations”; precision and edge-case behavior can differ from real `float`-native libc functions.
- Double-rounding and range differences are possible.

## Test/Build Signals
- Presence/absence is controlled by configure-detected `_GLIBCXX_HAVE_*F` macros.
- Useful validation includes basic numeric sanity plus edge-case comparisons on targets that actually use the stubs.
