# Research: sources/llvm-project/flang/include/flang/Common/api-attrs.h

## Purpose
This file centralizes runtime API, variable, offload, device, diagnostic, noinline, optnone, and endianness attribute macros.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type members`
- `macro FORTRAN_RUNTIME_API_ATTRS_H_`
- `macro RT_EXT_API_GROUP_BEGIN`
- `macro RT_EXT_API_GROUP_END`
- `macro RT_OFFLOAD_API_GROUP_BEGIN`
- `macro RT_OFFLOAD_API_GROUP_END`
- `macro RT_OFFLOAD_VAR_GROUP_BEGIN`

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
