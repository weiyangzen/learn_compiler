# Research: sources/llvm-project/flang/include/flang/Runtime/c-or-cpp.h

## Purpose
Provides compatibility macros that let runtime headers expose C-compatible declarations while also taking advantage of C++ syntax when compiled as C++.

## Important APIs/Data Structures
- `IF_CPLUSPLUS`, `IF_NOT_CPLUSPLUS`, and `DEFAULT_VALUE` conditionally emit C++ or C syntax.
- `RESTRICT` maps to `__restrict` in C++ and `restrict` in C.
- `FORTRAN_EXTERN_C_BEGIN` and `FORTRAN_EXTERN_C_END` bracket C ABI declarations.
- `NORETURN` and `NO_ARGUMENTS` normalize attributes and empty parameter lists.

## Control Flow
There is no runtime control flow. Preprocessor branches select definitions based on `__cplusplus`.

## Dependencies
In C mode it includes `<stdbool.h>` so boolean declarations remain available.

## Integration Points
Used by C-compatible runtime headers such as `main.h` and `stop.h` to keep a single declaration source for C and C++ compilation units. It also supports default arguments in C++ while suppressing them in C.

## Risks
Macro misuse can produce different function signatures between C and C++. `FORTRAN_EXTERN_C_END` expands with a backslash-wrapped brace and should be used as intended. Default arguments exist only for C++ callers, so C call sites must provide complete argument lists where needed.

## Test/Build Signals
The main signal is that headers using these macros compile cleanly as both C and C++. ABI checks should confirm the same external symbol names and compatible signatures across languages.
