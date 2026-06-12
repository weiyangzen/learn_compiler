# Research: sources/gcc/libstdc++-v3/include/c_compatibility/math.h

## Purpose
This compatibility header recreates the `<math.h>` surface for C++ by combining `<cmath>` with selective global `using` declarations and optional special-function exposure.

## Important APIs/Data Structures
The file re-exports the classic math function set such as `abs`, `sin`, `pow`, `sqrt`, and `fmod`. When `_GLIBCXX_USE_C99_MATH` is enabled it also exposes classification and comparison functions such as `fpclassify`, `isfinite`, and `isunordered`. For C++11 with `_GLIBCXX_USE_C99_MATH_FUNCS`, it adds the larger C99 function family such as `acosh`, `nextafter`, `round`, and `trunc`. If `__STDCPP_WANT_MATH_SPEC_FUNCS__ != 0`, it also pulls the IS 29124 special functions into the global namespace, and `lerp` is added for post-C++17 modes.

## Control Flow
For non-C++ mode or when `_GLIBCXX_INCLUDE_NEXT_C_HEADERS` is set, the header just `#include_next`s the C library `<math.h>`. Otherwise it includes `<cmath>`, exports selected `std` symbols into the compatibility surface, and widens that export set based on C99 and language-version feature macros.

## Dependencies
Its direct dependency is `<cmath>`, plus the next system `<math.h>` in the explicit pass-through case.

## Integration Points
This header is the main bridge between C's `<math.h>` expectations and libstdc++'s `<cmath>` and special-function implementations.

## Risks
The exported set changes substantially with `_GLIBCXX_USE_C99_MATH`, `_GLIBCXX_USE_C99_MATH_FUNCS`, `__STDCPP_WANT_MATH_SPEC_FUNCS__`, and the active C++ version. That means the same source can see different names depending on target configuration. The special-function branch intentionally differs from ordinary C++17 behavior by exposing functions globally when requested.

## Test/Build Signals
Useful signals are compile tests in multiple language modes that verify which names become visible, especially the C99 functions and special-function families. Runtime correctness is delegated to the underlying `<cmath>` implementation.
