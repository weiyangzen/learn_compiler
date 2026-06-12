# Research: sources/llvm-project/libc/test/src/string/strsep_test.cpp

## Purpose
Documents the LLVM libc unit test for `strsep`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `strsep`.
- Test cases: `LlvmLibcStrsepTest.NullSrc`, `LlvmLibcStrsepTest.NoTokenFound`, `LlvmLibcStrsepTest.TokenFound`, `LlvmLibcStrsepTest.DelimitersShouldNotBeIncludedInToken`, `LlvmLibcStrsepTest.SubsequentSearchesReturnNull`, `LlvmLibcStrsepTest.TopBitSet`, `LlvmLibcStrsepTest.CrashOnNullPtr`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::strsep`.

## Control Flow
The test binary runs independent cases: LlvmLibcStrsepTest.NullSrc, LlvmLibcStrsepTest.NoTokenFound, LlvmLibcStrsepTest.TokenFound, LlvmLibcStrsepTest.DelimitersShouldNotBeIncludedInToken, LlvmLibcStrsepTest.SubsequentSearchesReturnNull, LlvmLibcStrsepTest.TopBitSet, LlvmLibcStrsepTest.CrashOnNullPtr. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/signal_macros.h`, `src/string/strsep.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::strsep`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- death tests are sensitive to sanitizer/signal-handler configuration.
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_STREQ, EXPECT_STREQ, ASSERT_EQ, EXPECT_TRUE, ASSERT_DEATH.
- Includes death-test behavior that may be gated by build/sanitizer configuration.
