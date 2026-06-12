# Research: sources/gcc/libstdc++-v3/config/os/solaris/os_defines.h

## Purpose
This file injects Solaris-specific preprocessor fixes before the rest of libstdc++ headers are processed. Its main role is to request correct ISO C++ prototypes from Solaris system headers.

## Important APIs / Data Structures
- `_GLIBCXX_OS_DEFINES` is the include guard.
- `__CORRECT_ISO_CPP_MATH_H_PROTO`
- `__CORRECT_ISO_CPP_STDLIB_H_PROTO`
- `__CORRECT_ISO_CPP_STRING_H_PROTO`
- `__CORRECT_ISO_CPP_WCHAR_H_PROTO`

## Control Flow
- There is no runtime control flow.
- At compile time, the four `__CORRECT_ISO_CPP_*` macros are defined only when `__cplusplus >= 199711L`, ensuring Solaris headers expose C++-appropriate overloads and declarations.

## Dependencies
- Depends on Solaris system headers honoring the `__CORRECT_ISO_CPP_*` feature-test macros.
- Included early by libstdc++ before standard C headers are pulled in.

## Integration Points
- Affects how Solaris `<math.h>`, `<stdlib.h>`, `<string.h>`, and `<wchar.h>` present declarations to libstdc++ and user code.
- Helps prevent prototype mismatches that would otherwise leak into large parts of the standard library.

## Risks
- If Solaris changes or removes support for these macros, the header becomes ineffective or harmful.
- Because the definitions happen globally and early, mistakes can alter overload resolution or header contents across the library.

## Test / Build Signals
- Build success of headers that rely on correct ISO C++ prototypes is the main signal this file is doing its job.
- Runtime testing is indirect; failures would more likely manifest as compile errors, ambiguous overloads, or ABI mismatches than as isolated runtime bugs.
