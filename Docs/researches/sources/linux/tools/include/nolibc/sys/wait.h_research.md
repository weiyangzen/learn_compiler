# Research: sources/linux/tools/include/nolibc/sys/wait.h

## Purpose

`sys/wait.h` implements nolibc wait APIs using `waitid()` as the backend.

## Important APIs and Data Structures

Important APIs are `_sys_waitid()`, `waitid()`, `waitpid()`, and `wait()`. `waitpid()` translates pid selector semantics into `P_ALL`, `P_PID`, or `P_PGID` and converts `siginfo_t` child status into traditional wait status bits.

## Control Flow

`waitpid()` validates `INT_MIN`, derives the wait id type and id from the requested pid, forces `WEXITED`, calls `waitid()`, and maps `CLD_EXITED`, `CLD_KILLED`, `CLD_DUMPED`, `CLD_STOPPED`, `CLD_TRAPPED`, and `CLD_CONTINUED` to the status integer. `wait()` delegates to `waitpid(-1, ...)`.

## Dependencies

The header includes `../nolibc.h`, `../arch.h`, `../std.h`, and `../types.h`, and relies on signal/wait constants from Linux headers pulled into the nolibc graph.

## Integration Points

It is included by `nolibc.h` and pairs with process creation wrappers from `sys.h` and architecture-specific fork handling.

## Risks

Status encoding must match libc expectations. Edge cases such as `WNOHANG`, stopped children, continued children, and negative process groups are easy to regress.

## Test and Build Signals

Signals include fork/wait tests for normal exit and signal termination, `WNOHANG` behavior, process-group waits, `INT_MIN` error handling, and cross-architecture process tests.
