# Research: sources/llvm-project/libc/utils/MPFRWrapper/MPCommon.h

## Purpose
- Declares shared MPFR wrapper types, constants, and the `MPFRNumber` API used by floating-point reference comparisons.

## Important APIs/Data Structures
- `MPFRNumber` exposes constructors from MPFR/native inputs, arithmetic and transcendental operations, conversions, and diagnostics.
- `RoundingMode` aliases the UnitTest rounding-mode helpers.
- `FPBits` aliases libc floating-point bit utilities.
- Local declarations: `struct ExtraPrecision`, `struct ExtraPrecision`, `struct ExtraPrecision`, `struct ExtraPrecision`, `struct ExtraPrecision`, `struct ExtraPrecision`, `struct ExtraPrecision`, `class MPFRNumber`

## Control Flow
- Higher-level MPFR matchers include this header, create `MPFRNumber` values, run operations, and compare the resulting value or auxiliary integer output against libc results.

## Dependencies
- Includes: `"hdr/stdint_proxy.h"`, `"src/__support/CPP/string.h"`, `"src/__support/CPP/type_traits.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/properties/types.h"`, `"test/UnitTest/RoundingModeUtils.h"`, `"mpfr_inc.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- Header-level API changes have broad impact on MPFR and MPC wrappers.
- Conditional floating-type support must track libc platform type macros.

## Test/Build Signals
- Source length: 353 lines.
