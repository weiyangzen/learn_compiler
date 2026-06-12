# Research: sources/llvm-project/libc/test/src/sys/stat/mkdirat_test.cpp

## Purpose
Documents the LLVM libc unit test for `mkdirat`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `mkdirat`.
- Test cases: `LlvmLibcMkdiratTest.CreateAndRemove`, `LlvmLibcMkdiratTest.BadPath`.
- Fixtures/helpers/data structures: `LlvmLibcMkdiratTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::mkdirat`.

## Control Flow
The test binary runs independent cases: LlvmLibcMkdiratTest.CreateAndRemove, LlvmLibcMkdiratTest.BadPath. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/sys_stat_macros.h`, `src/sys/stat/mkdirat.h`, `src/unistd/rmdir.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`, `hdr/fcntl_macros.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::mkdirat`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/stat`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.

## Test/Build Signals
- Assertion surface: ASSERT_THAT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
