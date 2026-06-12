# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_interceptors_posix.cpp

## Purpose
Exhaustively tests POSIX RTSan interceptors by checking that unsafe POSIX/libc calls die in realtime contexts and forward successfully outside realtime contexts.

## Important APIs/Data Structures
Uses many gtest tests and fixtures for files, directories, mapped memory, pthread mutex/rwlock state, epoll/kqueue, and sockets. Test helpers include `ExpectRealtimeDeath`, `ExpectNonRealtimeSurvival`, platform `SANITIZER_INTERCEPT_*` guards, and file-offset suffix helpers such as `MAYBE_APPEND_64`.

## Control Flow
Tests generally create the minimal resource needed, wrap one intercepted function call in a lambda, assert realtime death with the expected intercepted method name, then assert non-realtime survival. Fixtures manage setup/teardown for open files, mappings, directories, and synchronization primitives. A few tests verify forwarding semantics, such as file mode creation, ioctl argument handling, null free survival, and syscall/getpid behavior.

## Dependencies
Depends on POSIX APIs, sanitizer platform/interceptor feature macros, RTSan test utilities, gtest/gMock, and the runtime interceptors registered by `rtsan_interceptors_posix.cpp`.

## Integration Points
Built as an instrumented RTSan test source with `-fsanitize=realtime`. It is the direct validation suite for the POSIX interceptor implementation and optional `_FILE_OFFSET_BITS=64` glibc variant.

## Risks
Tests are heavily platform-gated because API availability differs across Linux, Darwin, musl, glibc, and other POSIX targets. Resource cleanup must be reliable despite death tests running in subprocesses. Expected function-name strings must stay synchronized with interceptor notification names.

## Test/Build Signals
Passing this test file gives broad signal for allocation, mmap, filesystem, stdio, pthread, sleep/scheduler, socket, poll/select/epoll/kqueue, inotify/timerfd/eventfd, pipe, process, and syscall interceptors.

