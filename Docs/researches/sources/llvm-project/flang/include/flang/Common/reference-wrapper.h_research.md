# Research: sources/llvm-project/flang/include/flang/Common/reference-wrapper.h

## Purpose
This file supplies a device-compatible fallback for `std::reference_wrapper`, `ref`, and `cref`.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type _Tp`
- `type _Up`
- `type __is_same_uncvref`
- `type reference_wrapper`
- `type __remove_cvref_t`
- `type type`
- `function __fun`
- `function reference_wrapper`
- `function operator`
- `function invoke`
- `function ref`
- `function cref`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `<functional>`
- `<type_traits>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
