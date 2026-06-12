# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_nolibc_test.cpp

## Purpose
This Linux x86_64 test verifies that a separate sanitizer_common no-libc binary can start and exit without depending on libc startup.

## Important APIs/Data Structures
It uses the global `argv0` from the test harness, constructs a sibling executable name with `-Nolibc`, calls `system`, and checks `WIFEXITED` plus `WEXITSTATUS`.

## Control Flow
When `SANITIZER_LINUX` and `__x86_64__` are true, the test runs the nolibc companion executable and expects clean exit status zero.

## Dependencies
The file depends on sanitizer platform macros, GoogleTest, `<stdlib.h>`, and the presence of the separately built no-libc test binary.

## Integration Points
It links with `sanitizer_nolibc_test_main.cpp`, which provides a raw `_start` using sanitizer internal exit. Together they validate low-level startup independence.

## Risks
The test assumes the build system places the companion binary next to the main test binary using the expected suffix. It is skipped outside Linux x86_64.

## Test/Build Signals
Passing indicates the no-libc sanitizer_common test executable is built, runnable, and exits through sanitizer internal libc shims.
