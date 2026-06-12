# Research: sources/linux/tools/testing/selftests/mm/process_madv.c

## Purpose
This selftest validates `process_madvise()` behavior for current-process and remote-process targets. It covers non-contiguous iovecs, remote `MADV_COLLAPSE`, exited pidfds, invalid pidfds, invalid vector length, and invalid flags.

## Important APIs/data structures
The `process_madvise` fixture stores page size, child pid, local `PIDFD_SELF`, and optional remote pidfd. `sys_process_madvise()` wraps `syscall(__NR_process_madvise, ...)`. Tests use `struct iovec` arrays, pidfds from `pidfd_open`, and a pipe-carried `child_info` structure for remote address discovery.

## Control flow
The `basic` test maps ten pages, advises four non-contiguous pages with `MADV_DONTNEED`, and verifies those pages zero while an unadvised page remains unchanged. `remote_collapse` forks a child that faults a 2-PMD-size mapping, sends its address to the parent, and expects `process_madvise(..., MADV_COLLAPSE)` to report one huge-page length processed. Remaining tests assert errno for an exited pidfd, invalid fd, excessive `vlen`, and unsupported flags.

## Dependencies
It depends on `kselftest_harness.h`, `vm_util.h`, `../pidfd/pidfd.h`, `__NR_process_madvise`, `__NR_pidfd_open`, and `read_pmd_pagesize()`. Some operations require permissions to advise another process, so remote cases can skip on `EPERM`.

## Integration points
`run_vmtests.sh` invokes this as `./process_madv` under the `process_madv` category. It exercises kernel process_madvise paths, pidfd lifetime checks, remote mm access checks, and the `MADV_COLLAPSE` integration with THP collapse code.

## Risks
The remote-collapse test verifies only syscall result length and address handling, not the final hugepage state. Permission policy, pid namespace behavior, and kernel feature availability can produce skips. Fixture teardown must kill child processes and close pidfds after assertions or skips.

## Test/build signals
Build success requires pidfd and madvise constants. Runtime pass signals include expected processed byte counts and errno values. Skips mention lack of permission, unsupported advice, invalid parameters on older kernels, mmap failure, or unreadable PMD size.
