# Research: sources/linux/tools/testing/selftests/mm/mrelease_test.c

## Purpose
This test validates `process_mrelease()` on a killed child process with allocated memory. It also checks negative cases for invalid pidfds, invalid flags, and attempts to release a live process without pending `SIGKILL`.

## Important APIs/data structures
The main interfaces are `syscall(__NR_process_mrelease)`, `syscall(__NR_pidfd_open)`, `fork()`, `kill(SIGKILL)`, `waitpid()`, pipes for child readiness, and `mmap()` to fault child memory. `MB()` converts MiB to bytes and `MAX_SIZE_MB` bounds retry growth.

## Control flow
`main()` first checks wrong-pidfd behavior and skips if the syscall is missing. It then forks a child that maps and faults memory, signals readiness, and waits to be killed. The parent opens a pidfd, runs negative live-process tests, sends `SIGKILL`, tries `process_mrelease()`, and retries with larger child memory if the child exits too quickly and `ESRCH` is returned.

## Dependencies
The test depends on pidfd support, `process_mrelease`, `vm_util.h` for `psize()`, and process lifecycle semantics around killed-but-not-yet-reaped children.

## Integration points
It is a standalone mm kselftest. It ties process memory reclamation to pidfd process management, so it covers both mm teardown and pidfd syscall behavior.

## Risks
The success path is timing-sensitive because `process_mrelease()` must run while the killed child still has releasable memory. The retry loop mitigates this by increasing allocation size up to 1 GiB. Restricted environments may block pidfd or syscall availability.

## Test/build signals
The plan has one positive result: successfully reaping a child with some allocation size. Missing `process_mrelease` returns a kselftest skip.
