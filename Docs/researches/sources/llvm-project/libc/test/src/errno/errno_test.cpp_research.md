# Research: sources/llvm-project/libc/test/src/errno/errno_test.cpp

## Purpose
Verifies that the libc errno storage exposed through libc_errno can be written and observed by errno-aware test matchers.

## Important APIs/Data Structures
Uses src/__support/libc_errno.h and ASSERT_ERRNO_EQ from ErrnoCheckingTest support. The test writes integer value 123 to libc_errno.

## Control Flow
The Basic test assigns a known value to libc_errno and immediately asserts that the current errno value matches it.

## Dependencies
Depends on libc errno support and UnitTest/ErrnoCheckingTest headers.

## Integration Points
Registered by errno/CMakeLists.txt in libc_errno_unittests. It is a low-level sanity check for later tests that depend on ASSERT_ERRNO_EQ and ASSERT_ERRNO_SUCCESS.

## Risks
Only direct storage behavior is covered; no thread-local or API-side errno setting behavior is exercised here.

## Test/Build Signals
Runtime signal is a single passing Basic test after assigning 123 to libc_errno.
