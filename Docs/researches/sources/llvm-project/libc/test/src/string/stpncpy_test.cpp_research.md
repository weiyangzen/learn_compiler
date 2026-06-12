# Research: sources/llvm-project/libc/test/src/string/stpncpy_test.cpp

## Purpose
Documents the LLVM libc unit test for `stpncpy`. The file verifies single-function string behavior, buffer termination, pointer return contracts, and edge cases around empty strings or embedded NULs through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `stpncpy`.
- Test cases: `LlvmLibcStpncpyTest.Untouched`, `LlvmLibcStpncpyTest.CopyOne`, `LlvmLibcStpncpyTest.CopyNull`, `LlvmLibcStpncpyTest.CopyPastSrc`, `LlvmLibcStpncpyTest.CopyTwoNoNull`, `LlvmLibcStpncpyTest.CopyTwoWithNull`, `LlvmLibcStpncpyTest.CrashOnNullPtr`.
- Fixtures/helpers/data structures: `class LlvmLibcStpncpyTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::stpncpy`.

## Control Flow
The test binary runs independent cases: LlvmLibcStpncpyTest.Untouched, LlvmLibcStpncpyTest.CopyOne, LlvmLibcStpncpyTest.CopyNull, LlvmLibcStpncpyTest.CopyPastSrc, LlvmLibcStpncpyTest.CopyTwoNoNull, LlvmLibcStpncpyTest.CopyTwoWithNull, LlvmLibcStpncpyTest.CrashOnNullPtr. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/signal_macros.h`, `src/__support/CPP/span.h`, `src/string/stpncpy.h`, `test/UnitTest/Test.h`, `stddef.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::stpncpy`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/string`.

## Risks
- death tests are sensitive to sanitizer/signal-handler configuration.
- String tests are sensitive to exact NUL placement, destination capacity, signed-char ordering, and pointer identity expectations.

## Test/Build Signals
- Assertion surface: ASSERT_EQ, ASSERT_DEATH.
- Includes death-test behavior that may be gated by build/sanitizer configuration.
