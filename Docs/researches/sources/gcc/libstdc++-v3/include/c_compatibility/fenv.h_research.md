# Research: sources/gcc/libstdc++-v3/include/c_compatibility/fenv.h

## Purpose
This header provides C floating-point-environment facilities under the `<fenv.h>` name while adapting them to C++ namespace rules.

## Important APIs/Data Structures
When `_GLIBCXX_USE_C99_FENV` is enabled for C++11 and later, it re-exports `fenv_t`, `fexcept_t`, and the floating-point environment functions such as `feclearexcept`, `fegetexceptflag`, `feraiseexcept`, `fesetround`, `fegetenv`, and `feupdateenv` into `std`.

## Control Flow
The file first suppresses pedantic warnings around `#include_next`, includes `<bits/c++config.h>`, and conditionally includes the next system `<fenv.h>`. For C++11 and later with C99 fenv support, it `#undef`s the function-like macros that some C libraries provide and then adds `using ::name;` declarations inside `namespace std`.

## Dependencies
Direct dependencies are `<bits/c++config.h>` and the next system `<fenv.h>` when `_GLIBCXX_HAVE_FENV_H` is true.

## Integration Points
This wrapper is how C++ code gets a standard-library view of the C floating-point environment API without being blocked by C macro spellings.

## Risks
Support is conditional on `_GLIBCXX_HAVE_FENV_H` and `_GLIBCXX_USE_C99_FENV`, so freestanding or limited hosts may expose little or nothing. The explicit `#undef` sequence is necessary for namespace imports but also means the wrapper assumes the C library macro layout.

## Test/Build Signals
Compile-time signals are the presence of the configuration macros and the system header. Useful tests include including `<fenv.h>` in C++11+ mode and verifying both the types and the rounding/exception APIs are reachable through `std`.
