# Research: sources/llvm-project/libc/utils/MPFRWrapper/MPCommon.cpp

## Purpose
- Implements the `MPFRNumber` RAII wrapper and high-precision scalar math operations used as libc floating-point test oracles.

## Important APIs/Data Structures
- `MPFRNumber` owns an `mpfr_t`, precision, and rounding mode.
- Methods wrap MPFR operations including elementary functions, trig/hyperbolic variants, `frexp`, `remquo`, `fma`, rounding, and conversion to libc floating types.
- `str()` and `dump()` provide diagnostic output.

## Control Flow
- Constructors initialize MPFR state, each method creates a result wrapper and invokes the matching MPFR routine, and conversion methods round back into target floating-point storage.

## Dependencies
- Includes: `"MPCommon.h"`, `"src/__support/CPP/string_view.h"`, `"src/__support/FPUtil/bfloat16.h"`, `"src/__support/FPUtil/cast.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/properties/types.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- MPFR precision and rounding mode must match each tested libc contract.
- The wrapper spans many math operations, so an operation mapping mistake can invalidate many downstream tests.

## Test/Build Signals
- Source length: 648 lines.
