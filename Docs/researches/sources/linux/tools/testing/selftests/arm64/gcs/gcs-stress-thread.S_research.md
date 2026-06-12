# Research: sources/linux/tools/testing/selftests/arm64/gcs/gcs-stress-thread.S

## Purpose
Standalone assembly workload used by `gcs-stress` to stress GCS context switching, signal delivery, recursive call/return activity, and syscall boundaries.

## Important APIs/Data Structures
Defines raw syscall helpers for printing, memory fill, signal installation, decimal output, and handlers for termination, tickle, and SIGSEGV. Uses `PR_SET_SHADOW_STACK_STATUS`, `PR_SHADOW_STACK_ENABLE`, `GCSPR_EL0`, `SEGV_CPERR`, and generated recursive functions `recurse1` and `recurse2`.

## Control Flow
`_start` enables GCS via raw prctl, installs signal handlers for `SIGTERM`, `SIGUSR1`, and `SIGSEGV`, prints `Running`, then loops alternating between two recursion functions. Each recursion returns through a syscall-adjacent path to increase scheduling/migration opportunities. `SIGTERM` exits 0; GCS-related `SIGSEGV` diagnostics exit through abort.

## Dependencies
Depends on arm64 raw syscalls and GCS support. It is linked without libc by the GCS Makefile.

## Integration Points
`gcs-stress.c` forks and execs this binary once per stress child, watches its stdout, sends `SIGUSR1`, and terminates it with `SIGTERM`.

## Risks
The program is intentionally infinite until signaled. Any signal-frame offset, raw constant, or instruction mismatch can turn context-switch stress into immediate abort. Diagnostic output is minimal by design.

## Test/Build Signals
Healthy startup prints `Running`; clean termination prints a signal message and exits 0. Abort exits 255.
