# Research: sources/llvm-project/libc/test/src/sys/stat/utimensat_test.cpp

## Purpose
Documents the LLVM libc unit test for `stat, utimensat, open, close`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `stat, utimensat, open, close`.
- Test cases: `LlvmLibcUtimensatTest.ChangeTimesSpecific`, `LlvmLibcUtimensatTest.InvalidNanoseconds`, `LlvmLibcUtimensatTest.UtimeNowAndOmit`.
- Fixtures/helpers/data structures: `LlvmLibcUtimensatTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`, `struct struct`, `struct stat`, `struct timespec`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::stat`, `LIBC_NAMESPACE::utimensat`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`.

## Control Flow
The test binary runs independent cases: LlvmLibcUtimensatTest.ChangeTimesSpecific, LlvmLibcUtimensatTest.InvalidNanoseconds, LlvmLibcUtimensatTest.UtimeNowAndOmit. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/fcntl_macros.h`, `hdr/sys_stat_macros.h`, `hdr/types/struct_timespec.h`, `src/fcntl/open.h`, `src/stdio/remove.h`, `src/sys/stat/stat.h`, `src/sys/stat/utimensat.h`, `src/unistd/close.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::stat`, `LIBC_NAMESPACE::utimensat`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/stat`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, ASSERT_ERRNO_SUCCESS, ASSERT_EQ, ASSERT_GT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
