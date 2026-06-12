# Research: sources/llvm-project/flang/include/flang/Decimal/decimal.h

## Purpose
This file declares the C and C++ decimal conversion API for binary-to-decimal and decimal-to-binary conversion.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type ConversionToDecimalResult`
- `type ConversionToBinaryResult`
- `type NS`
- `type ConversionResultFlags`
- `type DecimalConversionFlags`
- `type FortranRounding`
- `function ConvertToDecimal`
- `function ConvertToBinary`
- `function NS`
- `macro FORTRAN_DECIMAL_DECIMAL_H_`
- `macro EXTRA_DECIMAL_CONVERSION_SPACE`
- `macro NS`

## Control Flow
The class wraps raw bits, exposes exponent/significand/sign classification helpers, and mutates the raw value for next/previous and rounded representations.

## Dependencies
Direct source dependencies include:
- `"flang/Common/api-attrs.h"`
- `<stddef.h>`
- `"binary-floating-point.h"`

## Integration Points
This file integrates with Flang decimal conversion and runtime formatting/parsing paths, using `Fortran::common` real and integer traits.

## Risks
The main risk is that changes here affect many include-time users; template, macro, constexpr, and offload attributes should be checked on host and device-oriented builds.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
