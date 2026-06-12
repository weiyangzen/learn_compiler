# Research: sources/llvm-project/libc/test/src/sys/epoll/linux/epoll_wait_test.cpp

## Purpose
Documents the LLVM libc unit test for `epoll_create1, epoll_ctl, epoll_wait, close, pipe`. The file verifies Linux/POSIX syscall wrapper behavior, errno propagation, and resource lifecycle handling through concrete assertions against `LIBC_NAMESPACE` entry points.

## Important APIs/Data Structures
- Primary subject: `epoll_create1, epoll_ctl, epoll_wait, close, pipe`.
- Test cases: `LlvmLibcEpollWaitTest.Basic`.
- Fixtures/helpers/data structures: `LlvmLibcEpollWaitTest LIBC_NAMESPACE::testing::ErrnoCheckingTest`.
- Important invoked APIs/macros: `LIBC_NAMESPACE::epoll_create1`, `LIBC_NAMESPACE::epoll_ctl`, `LIBC_NAMESPACE::epoll_wait`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::pipe`.

## Control Flow
The test binary runs independent cases: LlvmLibcEpollWaitTest.Basic. Each case builds local inputs, invokes the target API, and checks return values, modified buffers, errno, or side effects.

## Dependencies
- Includes: `hdr/sys_epoll_macros.h`, `hdr/types/struct_epoll_event.h`, `src/sys/epoll/epoll_create1.h`, `src/sys/epoll/epoll_ctl.h`, `src/sys/epoll/epoll_wait.h`, `src/unistd/close.h`, `src/unistd/pipe.h`, `test/UnitTest/ErrnoCheckingTest.h`, `test/UnitTest/ErrnoSetterMatcher.h`, `test/UnitTest/Test.h`.
- Direct target/helper calls: `LIBC_NAMESPACE::epoll_create1`, `LIBC_NAMESPACE::epoll_ctl`, `LIBC_NAMESPACE::epoll_wait`, `LIBC_NAMESPACE::close`, `LIBC_NAMESPACE::pipe`.

## Integration Points
- Integrated by the CMake test declarations in or above `sources/llvm-project/libc/test/src/sys/epoll/linux`.

## Risks
- errno expectations can be platform- and kernel-version-sensitive, so failures may indicate wrapper translation or environment differences.
- file descriptor lifecycle is a risk because leaked descriptors can affect later tests.

## Test/Build Signals
- Assertion surface: ASSERT_THAT, ASSERT_ERRNO_SUCCESS, ASSERT_GT.
- Uses `ErrnoCheckingTest` so errno success/failure is part of the signal.
- Uses `ErrnoSetterMatcher` `Succeeds`/`Fails` matchers for return-value and errno validation.
