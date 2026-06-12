# Research: sources/llvm-project/libc/utils/MPCWrapper/MPCUtils.h

## Purpose
- Declares the MPC comparison interface used by complex math tests to match libc outputs against high-precision reference results.

## Important APIs/Data Structures
- `enum class Operation` names supported complex operations.
- `MPCMatcher` implements the UnitTest matcher protocol for complex output values.
- `EXPECT_MPC_MATCH_ROUNDING` and related helpers instantiate comparisons with an operation, input, tolerance, and rounding mode.
- Local declarations: `enum class Operation`, `struct BinaryInput`, `class MPCMatcher`

## Control Flow
- Tests construct an operation/input matcher, the matcher delegates to internal comparison functions implemented in `MPCUtils.cpp`, and failures print reference-vs-actual detail.

## Dependencies
- Includes: `"hdr/stdint_proxy.h"`, `"src/__support/CPP/type_traits.h"`, `"src/__support/complex_type.h"`, `"src/__support/macros/config.h"`, `"src/__support/macros/properties/complex_types.h"`, `"src/__support/macros/properties/types.h"`, `"test/UnitTest/RoundingModeUtils.h"`, `"test/UnitTest/Test.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- Template constraints must keep complex input/output combinations valid.
- Header inclusion depends on complex type feature macros and the MPC include shim.

## Test/Build Signals
- Source length: 269 lines.
