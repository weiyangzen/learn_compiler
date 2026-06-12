# Research: sources/llvm-project/libc/test/src/math/smoke/IsSignalingTest.h

## Purpose
This header validates issignaling-style predicates by distinguishing signaling NaNs from quiet NaNs and all non-NaN values.

## Important APIs/Data Structures
IsSignalingTest<T> uses IsSignalingFunc as int (*)(T), DECLARE_SPECIAL_CONSTANTS, and LIST_ISSIGNALING_TESTS to emit two TEST_F cases.

## Control Flow
The special-number method checks that only positive and negative signaling NaNs return 1. The rounded-number method verifies representative finite values return 0.

## Dependencies
Dependencies are FEnvSafeTest, FPMatcher, UnitTest, and hdr/math_macros.h.

## Integration Points
It integrates typed issignaling implementations into the libc smoke suite with uniform expectations for every supported floating type.

## Risks
Risk centers on target/compiler behavior when passing sNaNs by value and on floating formats whose signaling bit convention differs.

## Test/Build Signals
Signals are 1 only for sNaN and neg_sNaN, 0 for quiet NaNs, infinities, normals, denormals, zeros, and finite literals.
