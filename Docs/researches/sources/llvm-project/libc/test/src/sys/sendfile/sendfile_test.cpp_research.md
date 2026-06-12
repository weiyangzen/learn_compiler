# Research: sources/llvm-project/libc/test/src/sys/sendfile/sendfile_test.cpp

## Purpose
Documents the LLVM libc unit test for `sendfile, open, close, read, write, unlink`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `sendfile, open, close, read, write, unlink`.
- Test cases: `LlvmLibcSendfileTest.CreateAndTransfer`.
- Fixtures/helpers/data structures: `LlvmLibcSendfileTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::sendfile`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::read`, `LIBC_NAMESPACE::write`, `LIBC_NAMESPACE::unlink`.

## Control Flow
The test binary runs independent cases: LlvmLibcSendfileTest.CreateAndTransfer. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `src/__support/CPP/string_view.h`, `src/fcntl/open.h`, `src/sys/sendfile/sendfile.h`, `src/unistd/close.h`, `src/unistd/read.h`, `src/unistd/unlink.h`, `src/unistd/write.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`, `hdr/fcntl_macros.h`, `sys/stat.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::sendfile`, `LIBC_NAMESPACE::open`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::read`, `LIBC_NAMESPACE::write`, `LIBC_NAMESPACE::unlink`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/sendfile`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, ASSERT_ERRNO_SUCCESS, ASSERT_EQ, ASSERT_GT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
