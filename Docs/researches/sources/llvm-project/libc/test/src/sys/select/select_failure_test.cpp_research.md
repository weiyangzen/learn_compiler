# Research: sources/llvm-project/libc/test/src/sys/select/select_failure_test.cpp

## Purpose
Documents the LLVM libc unit test for `select`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `select`.
- Test cases: `LlvmLibcSelectTest.SelectInvalidFD`.
- Fixtures/helpers/data structures: `LlvmLibcSelectTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`, `struct timeval`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::select`, `FD_ZERO`.

## Control Flow
The test binary runs independent cases: LlvmLibcSelectTest.SelectInvalidFD. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/sys/select/select.h`, `src/unistd/read.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`, `sys/select.h`, `unistd.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::select`, `FD_ZERO`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/select`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.

## Test/Build Signals
- Assertion surface: ASSERT_THAT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
