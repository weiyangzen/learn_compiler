# Research: sources/llvm-project/libc/test/src/fcntl/creat_test.cpp

## Purpose
Checks that LIBC_NAMESPACE::creat creates a file that can subsequently be opened with LIBC_NAMESPACE::open.

## Important APIs/Data Structures
Uses creat, open, close, S_IRWXU, ErrnoCheckingTest, and ErrnoSetterMatcher::Succeeds.

## Control Flow
CreatAndOpen creates testdata/creat.test with user permissions, asserts success and a positive fd, closes it, reopens the same path read-only, verifies success, then closes again.

## Dependencies
Depends on libc fcntl creat/open, unistd close, errno support, errno matchers, and sys/stat.h mode macros.

## Integration Points
Registered by fcntl/CMakeLists.txt in libc_fcntl_unittests. It shares the fcntl testdata directory convention with the other fcntl tests.

## Risks
The TODO notes the created test file is not removed. Repeated runs rely on creat/open flags and filesystem permissions rather than cleanup isolation.

## Test/Build Signals
Runtime signal is successful descriptor creation/opening and Succeeds(0) close results with errno success after each open-like call.
