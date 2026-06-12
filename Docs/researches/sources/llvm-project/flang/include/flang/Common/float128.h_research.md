# Research: sources/llvm-project/flang/include/flang/Common/float128.h

## Purpose
This file detects available 128-bit floating-point C types and exposes `CFloat128Type` and C complex aliases when supported.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type CFloat128Type`
- `type CFloat128ComplexType`
- `macro FORTRAN_COMMON_FLOAT128_H_`
- `macro HAS_FLOAT128`
- `macro HAS_LDBL128`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `<float.h>`
- `<cstddef>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
