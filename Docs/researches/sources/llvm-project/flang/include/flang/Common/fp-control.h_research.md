# Research: sources/llvm-project/flang/include/flang/Common/fp-control.h

## Purpose
This file defines the `FLANG_FP_TRAP_ON` pragma abstraction for code that needs floating-point exception access.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `macro FORTRAN_COMMON_FP_CONTROL_H_`
- `macro FLANG_FP_TRAP_ON`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `standard C/C++ and nearby Flang headers`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
