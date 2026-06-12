# Research: sources/llvm-project/libc/utils/MPFRWrapper/MPFRUtils.h

## Purpose
- Declares MPFR-backed UnitTest matchers and input/output carrier types for libc math tests.

## Important APIs/Data Structures
- `enum class Operation` enumerates supported unary, binary, ternary, and multi-output math operations.
- `BinaryInput`, `TernaryInput`, and `BinaryOutput` model operation arity and auxiliary integer outputs.
- `MPFRMatcher` implements matching, tolerance, rounding, and diagnostic hooks.
- `EXPECT_MPFR_MATCH*` helpers expose the matcher to tests.
- Local declarations: `enum class Operation`, `struct BinaryInput`, `struct TernaryInput`, `struct BinaryOutput`, `struct AreMatchingBinaryInputAndBinaryOutput`, `struct AreMatchingBinaryInputAndBinaryOutput`, `struct IsBinaryInput`, `struct IsBinaryInput`, `struct IsTernaryInput`, `struct IsTernaryInput`, plus 4 more

## Control Flow
- A test selects an `Operation`, wraps inputs if needed, supplies the libc output and ULP tolerance, and the matcher delegates to implementation functions in `MPFRUtils.cpp`.

## Dependencies
- Includes: `"hdr/stdint_proxy.h"`, `"src/__support/CPP/type_traits.h"`, `"src/__support/macros/config.h"`, `"test/UnitTest/RoundingModeUtils.h"`, `"test/UnitTest/Test.h"`
- Depends on local libc support headers and external numerical libraries where included.

## Integration Points
- Integrated by the surrounding LLVM libc CMake test or utility targets; this report intentionally does not infer unlisted parent configuration.

## Risks
- Template dispatch must reject invalid operation/input/output combinations at compile time.
- Enum boundary markers are used for operation categorization and must remain ordered correctly.

## Test/Build Signals
- Source length: 494 lines.
