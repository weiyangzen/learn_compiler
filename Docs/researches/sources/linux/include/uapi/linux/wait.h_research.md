# Research: sources/linux/include/uapi/linux/wait.h

## Purpose
Defines wait option flags and id types used by wait-family system calls and related process waiting APIs.

## Important APIs/data structures
Exports `WNOHANG`, `WUNTRACED`, `WSTOPPED`, `WEXITED`, `WCONTINUED`, `WNOWAIT`, internal Linux flags `__WNOTHREAD`, `__WALL`, `__WCLONE`, and id type constants `P_ALL`, `P_PID`, `P_PGID`, and `P_PIDFD`.

## Control flow
User space passes these flags to wait operations to select child state transitions and whether to reap or only observe status.

## Dependencies
The header has no includes and is intentionally minimal.

## Integration points
Used by libc, process supervisors, shells, debuggers, pidfd-aware tools, and kernel syscall implementations.

## Risks
Flag values are ABI-stable and overlap with libc expectations. Misusing internal `__W*` flags can change which children are observed.

## Test/build signals
Signals include waitpid/waitid tests for exited, stopped, continued, nonblocking, no-reap, process-group, and pidfd cases.
