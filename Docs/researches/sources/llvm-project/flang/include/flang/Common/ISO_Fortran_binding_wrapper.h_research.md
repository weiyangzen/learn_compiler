# Research: sources/llvm-project/flang/include/flang/Common/ISO_Fortran_binding_wrapper.h

## Purpose
This file wraps `ISO_Fortran_binding.h` so Flang compiler/runtime code gets the right namespace and offload API attributes.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `macro FORTRAN_COMMON_ISO_FORTRAN_BINDING_WRAPPER_H_`
- `macro FORTRAN_ISO_NAMESPACE_`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `<stddef.h>`
- `"api-attrs.h"`
- `"flang/ISO_Fortran_binding.h"`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
