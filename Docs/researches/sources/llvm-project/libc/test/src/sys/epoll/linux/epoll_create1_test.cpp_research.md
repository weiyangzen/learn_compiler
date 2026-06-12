# Research: sources/llvm-project/libc/test/src/sys/epoll/linux/epoll_create1_test.cpp

## Purpose
Documents the LLVM libc unit test for `epoll_create1, epoll_create, close`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `epoll_create1, epoll_create, close`.
- Test cases: `LlvmLibcEpollCreate1Test.Basic`, `LlvmLibcEpollCreate1Test.CloseOnExecute`.
- Fixtures/helpers/data structures: `LlvmLibcEpollCreate1Test LIBC_NAMESPACE::testing::ErrnoCheckingTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::epoll_create1`, `LIBC_NAMESPACE::close`.

## Control Flow
The test binary runs independent cases: LlvmLibcEpollCreate1Test.Basic, LlvmLibcEpollCreate1Test.CloseOnExecute. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/sys_epoll_macros.h`, `src/sys/epoll/epoll_create1.h`, `src/unistd/close.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::epoll_create1`, `LIBC_NAMESPACE::close`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/epoll/linux`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, ASSERT_ERRNO_SUCCESS, ASSERT_GT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
