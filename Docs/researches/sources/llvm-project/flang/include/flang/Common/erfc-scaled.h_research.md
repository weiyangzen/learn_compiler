# Research: sources/llvm-project/flang/include/flang/Common/erfc-scaled.h

## Purpose
This file implements a templated scaled complementary error function approximation usable by runtime/offload code.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `function ErfcScaled`
- `function static_assert`
- `macro FORTRAN_COMMON_ERFC_SCALED_H_`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"flang/Common/api-attrs.h"`
- `<cmath>`
- `<limits>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
