# Research: sources/llvm-project/flang/include/flang/Common/Fortran-consts.h

## Purpose
This file defines shared Fortran category enums, I/O statement classifications, defined-I/O variants, maximum rank, and runtime rounding-mode values.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type RoundingMode`
- `type TypeCategory`
- `type VectorElementCategory`
- `type IoStmtKind`
- `type DefinedIo`
- `macro FORTRAN_COMMON_FORTRAN_CONSTS_H_`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `"enum-class.h"`
- `<cstdint>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
