# Research: sources/llvm-project/flang/include/flang/Decimal/binary-floating-point.h

## Purpose
This file models generalized IEEE binary floating-point bit fields and rounding behavior for decimal conversion code.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type BinaryFloatingPointNumber`
- `type FortranRounding`
- `type RawType`
- `function static_assert`
- `function BinaryFloatingPointNumber`
- `function raw`
- `function memcpy`
- `function BiasedExponent`
- `function UnbiasedExponent`
- `function Significand`
- `function Fraction`
- `macro FORTRAN_DECIMAL_BINARY_FLOATING_POINT_H_`

## Control Flow
The class wraps raw bits, exposes exponent/significand/sign classification helpers, and mutates the raw value for next/previous and rounded representations.

## Dependencies
Direct source dependencies include:
- `"flang/Common/api-attrs.h"`
- `"flang/Common/real.h"`
- `"flang/Common/uint128.h"`
- `"flang/Runtime/freestanding-tools.h"`
- `<cinttypes>`
- `<climits>`
- `<cstring>`
- `<type_traits>`

## Integration Points
This file integrates with Flang decimal conversion and runtime formatting/parsing paths, using `Fortran::common` real and integer traits.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
