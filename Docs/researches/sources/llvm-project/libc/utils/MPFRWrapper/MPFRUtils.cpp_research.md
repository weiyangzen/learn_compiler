# Research: sources/llvm-project/libc/utils/MPFRWrapper/MPFRUtils.cpp

## Purpose
- Implements matcher-side dispatch from `Operation` enum values to `MPFRNumber` reference computations and diagnostics.

## Important APIs/Data Structures
- `internal::unary_operation`, `binary_operation`, and `ternary_operation` helpers compute MPFR reference outputs.
- `compare_*` functions evaluate ULP/tolerance checks for scalar and multi-output operations.
- `explain_*` functions format detailed mismatch messages.

## Control Flow
- The matcher converts libc inputs to `MPFRNumber`, evaluates the requested operation under the selected rounding mode, compares the result to libc output, and emits operation-specific diagnostics on failure.

## Dependencies
- Includes: `"MPFRUtils.h"`, `"MPCommon.h"`, `"src/__support/CPP/array.h"`, `"src/__support/CPP/stringstream.h"`, `"src/__support/FPUtil/bfloat16.h"`, `"src/__support/FPUtil/fpbits_str.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/properties/types.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- Switch coverage must stay synchronized with the `Operation` enum in `MPFRUtils.h`.
- ULP tolerance, NaN, infinity, and signed-zero comparisons are subtle and affect many math tests.

## Test/Build Signals
- Source length: 859 lines.
