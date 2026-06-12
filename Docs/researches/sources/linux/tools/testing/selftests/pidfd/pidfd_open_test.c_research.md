# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_open_test.c

## Purpose
Validates `pidfd_open()` for the current process, invalid arguments, pid reuse safety, and `/proc/self/fdinfo` reporting of `Pid` and `NSpid` fields.

## Important APIs/Data Structures
Defines fdinfo parsing helpers `safe_int`, whitespace trimmers, `get_pid_from_fdinfo_file`, and uses `sys_pidfd_open`, `pidfd_send_signal`, `waitpid`, `ioctl`, `mount`/namespace headers, and kselftest result helpers.

## Control Flow
`main` opens pidfds for known tasks, checks bad pid/flag combinations, parses fdinfo keys, compares the reported pid values with expected process identities, then exercises exit and reuse scenarios before reporting the kselftest plan.

## Dependencies
Depends on pidfd syscall wrappers from `pidfd.h`, `/proc/<pid>/fdinfo`, Linux pid namespace formatting, kselftest helpers, signals, wait, and standard file parsing APIs.

## Integration Points
Provides coverage for the pidfd-open syscall boundary and fdinfo ABI consumed by process-management tooling. It complements the broader pidfd tests by focusing on pidfd creation rather than polling or signaling.

## Risks
Parsing fdinfo is format-sensitive, and namespace-specific `NSpid` fields can differ by environment. PID reuse scenarios are inherently racy if the kernel or test host behaves differently under load.

## Test/Build Signals
Success is emitted as kselftest pass lines and zero exit. Compile failures usually indicate missing syscall numbers or pidfd helper declarations; runtime failures point to fdinfo parsing, open flags, or pid lifecycle regressions.
