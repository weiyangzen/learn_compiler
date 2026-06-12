# Research: sources/llvm-project/flang/include/flang/Common/float80.h

## Purpose
This file detects x87 80-bit floating-point support and exposes `CFloat80Type`/`CppFloat80Type` aliases.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type CFloat80Type`
- `type CppFloat80Type`
- `macro FORTRAN_COMMON_FLOAT80_H_`
- `macro HAS_FLOAT80`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `<float.h>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
