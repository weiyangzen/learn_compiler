# Research: sources/linux/tools/testing/selftests/mm/memfd_secret.c

## Purpose
This test validates the `memfd_secret` syscall contract. It checks that secret memory respects memlock limits, blocks ordinary file I/O, blocks `vmsplice()`, and is inaccessible to remote read mechanisms such as `process_vm_readv()` and ptrace.

## Important APIs/data structures
The file wraps `syscall(__NR_memfd_secret)` in `memfd_secret()`. It uses `mmap()` of the secret fd, `ftruncate()`, `vmsplice()`, `process_vm_readv()`, `ptrace(PTRACE_ATTACH/PTRACE_PEEKDATA)`, pipes, fork, `RLIMIT_MEMLOCK`, and libcap's `cap_set_proc()`. Global state tracks page size and memlock limits.

## Control flow
`prepare()` records page size and memlock limits, normalizes them to at least one page, sets the hard limit, and drops capabilities. `main()` creates and sizes a secret fd, then runs six tests. Remote access tests fork a child, map and fill secret memory in the parent, pass the address through a pipe, and classify the child exit status as pass/skip/fail.

## Dependencies
The file depends on `__NR_memfd_secret`; otherwise it returns `KSFT_SKIP`. It requires proc and ptrace-related kernel behavior, libcap headers/library, and permissions sufficient to adjust memlock limits and capabilities.

## Integration points
It is a standalone kselftest binary using the non-harness `kselftest.h` API. It probes interactions among secretmem, GUP-fast, ptrace, process_vm_readv, and memlock enforcement.

## Risks
Capability dropping and memlock limit manipulation can behave differently under containers or restricted runners. ptrace policy can fail for reasons unrelated to secret memory. Some negative paths intentionally treat a killed child as a blocked access pass.

## Test/build signals
The plan is six tests. Missing syscall support skips. Passing signals include blocked file I/O, memlock enforcement, `EFAULT` from `vmsplice()`, and blocked remote access reports.
