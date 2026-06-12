# Research: sources/llvm-project/flang/include/flang/Common/enum-class.h

## Purpose
This file defines the `ENUM_CLASS` macro and compile-time enum-name introspection helpers used throughout Flang.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type className`
- `type NAME`
- `function CountEnumNames`
- `function EnumNames`
- `function f`
- `macro FORTRAN_COMMON_ENUM_CLASS_H_`
- `macro ENUM_CLASS`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `<array>`
- `<functional>`
- `<string_view>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
