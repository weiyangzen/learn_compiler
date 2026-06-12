# Research: sources/llvm-project/flang/include/flang/Common/uint128.h

## Purpose
This file provides native or fallback signed/unsigned 128-bit integer types and host integer type selection helpers.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type Int128`
- `type HostUnsignedIntTypeHelper`
- `type HostSignedIntTypeHelper`
- `type UnsignedInt128`
- `type SignedInt128`
- `type uint128_t`
- `type int128_t`
- `type type`
- `function Int128`
- `function operator~`
- `function bool`
- `function uint64_t`

## Control Flow
The file is mostly header-level utility code: callers instantiate templates or include macros, then inline constexpr or RAII operations run directly at the call site.

## Dependencies
Direct source dependencies include:
- `"api-attrs.h"`
- `"leading-zero-bit-count.h"`
- `<cstdint>`
- `<type_traits>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The fallback arithmetic must exactly match native 128-bit integer behavior; shifts, sign extension, and division edge cases are high-risk.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
