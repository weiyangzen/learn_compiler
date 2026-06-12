# Research: sources/llvm-project/flang/include/flang/Common/reference-counted.h

## Purpose
This file provides a lightweight intrusive reference-counted base and pointer wrapper for non-thread-safe shared ownership.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type template`
- `type for`
- `type ReferenceCounted`
- `type CountedReference`
- `type type`
- `function ReferenceCounted`
- `function references`
- `function TakeReference`
- `function DropReference`
- `function CountedReference`
- `function Drop`
- `function bool`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `standard C/C++ and nearby Flang headers`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The implementation is explicitly not thread-safe, and the move-assignment body should be reviewed carefully because pointer transfer mistakes would leak or drop references.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
