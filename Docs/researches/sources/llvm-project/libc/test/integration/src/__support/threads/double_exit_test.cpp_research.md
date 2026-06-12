# Research: sources/llvm-project/libc/test/integration/src/__support/threads/double_exit_test.cpp

## Purpose
Exercises internal thread support behavior for `double_exit` where real runtime threads, exit, TLS, or futex behavior is required.

## Important APIs and Data Structures
functions/entrypoints `check`, `TEST_MAIN`.

## Control Flow
`TEST_MAIN` is the integration executable entrypoint. It invokes local helper paths (`check`) or direct assertions; failures propagate through integration-test assertions and process exit status.

## Dependencies
LLVM libc/test headers: `src/__support/threads/thread.h`, `src/stdlib/exit.h`, `test/IntegrationTest/test.h`. 

## Integration Points
Registered through the libc integration CMake hierarchy and run against built libc entrypoints plus real OS, process, thread, or GPU services as applicable.

## Risks
Concurrency timing, timeout values, and scheduler behavior can make failures intermittent if synchronization is under-specified.

## Test and Build Signals
Successful compilation into the relevant integration executable and a zero runtime exit status are the primary signals, except for files intentionally modeling expected crashes. The file defines `TEST_MAIN`, so the integration harness controls startup and result reporting.
