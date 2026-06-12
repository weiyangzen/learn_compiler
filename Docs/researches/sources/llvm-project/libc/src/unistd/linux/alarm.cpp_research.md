# Research: sources/llvm-project/libc/src/unistd/linux/alarm.cpp

## Purpose
Implements the Linux backend for the LLVM libc `alarm` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION(unsigned int, alarm, (unsigned int seconds))`. It uses syscall support and POSIX scalar types from the included headers.

## Control Flow
Calls the native `SYS_alarm` when available, otherwise emulates with `setitimer(ITIMER_REAL)`. Returns the previous remaining seconds or 0, with syscall errors propagated through errno handling.

## Dependencies
Direct includes are `src/unistd/alarm.h`, `src/__support/OSUtil/syscall.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `sys/syscall.h`, `hdr/types/struct_itimerval.h`. Referenced syscall numbers include `SYS_alarm`, `SYS_setitimer`.

## Integration Points
Connected to the declaration in `src/unistd/alarm.h` when present and to the Linux unistd CMake entrypoint target.

## Risks
Risks center on syscall availability across architectures, errno mapping, and preserving exact POSIX return conventions for success, partial success, and failure.

## Test/Build Signals
Build signals are Linux target compilation plus libc unistd tests for `alarm`, including error-path tests that validate `libc_errno`.
