# Research: sources/llvm-project/flang/include/flang/Common/optional.h

## Purpose
This file aliases `std::optional` normally and supplies a CUDA/device-friendly fallback optional implementation when needed.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type nullopt_t`
- `type optional`
- `type OptionalStorage`
- `function OptionalStorage`
- `function reset`
- `function optional`
- `function bool`
- `function has_value`
- `function move`
- `function emplace`
- `function new`
- `macro FORTRAN_COMMON_OPTIONAL_H`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `<optional>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
