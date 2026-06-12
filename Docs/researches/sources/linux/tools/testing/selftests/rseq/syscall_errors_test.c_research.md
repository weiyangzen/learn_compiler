# Research: sources/linux/tools/testing/selftests/rseq/syscall_errors_test.c

## Purpose
Validates errno behavior for expected success and failure cases of the raw `rseq` syscall.

## Important APIs/Data Structures
`sys_rseq()` wraps `syscall(__NR_rseq, ...)`. The test uses `struct rseq_abi` from `rseq_get_abi()`, `rseq_available()`, `RSEQ_SIG`, and `RSEQ_ABI_FLAG_UNREGISTER`.

## Control Flow
The process starts unregistered, checks invalid flags, unaligned ABI pointer, invalid size, and on eligible 64-bit builds an invalid address. It then registers, verifies double registration returns `EBUSY`, verifies unregister with a bad signature returns `EPERM`, unregisters successfully, and verifies double unregister returns `EINVAL`.

## Dependencies
Depends on `rseq.h`, libc syscall/errno interfaces, and architecture guards for address-space behavior.

## Integration Points
Used by the wrapper script that disables glibc rseq registration, ensuring this binary controls the thread registration state.

## Risks
Hard-coded length `32` and architecture exclusions must stay aligned with the ABI and kernel behavior. If libc pre-registers rseq, early assumptions fail, hence the wrapper dependency.

## Test/Build Signals
Success is process exit zero after all errno checks. Any unexpected return or errno exits with `-1`.
