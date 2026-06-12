# Research: sources/linux/tools/testing/selftests/rseq/legacy_check.c

## Purpose
This selftest checks legacy rseq registration semantics, especially that the kernel updates `cpu_id_start` during normal execution and signal delivery.

## Important APIs/Data Structures
The fixture calls `__rseq_register_current_thread(true, true)` to force no-libc legacy registration. `rseq_get_abi()` returns the per-thread `struct rseq_abi`, whose `cpu_id_start` is deliberately overwritten. `sigfn()` records `cpu_id_start` during `SIGUSR1`.

## Control Flow
Fixture setup registers rseq and skips cleanly for `-ENOSYS` or `-EBUSY`, then installs a `SIGUSR1` handler. The test overwrites `cpu_id_start` with `-1`, sleeps, and expects the kernel to restore it. It overwrites it again, raises `SIGUSR1`, and expects both the post-signal ABI field and the value seen in the handler to be valid.

## Dependencies
The file depends on `rseq.h`, `kselftest_harness.h`, signals, sleep, and errno conventions returned by the local rseq library.

## Integration Points
It is built as an extended test and also referenced by `run_legacy_check.sh` in the Makefile. It exercises `rseq.c` legacy allocation behavior and the kernel ABI layout from `rseq-abi.h`.

## Risks
If glibc owns rseq registration, the fixture skips unless the environment disables that ownership. Timing-sensitive behavior is limited to a one-second sleep, but heavily constrained systems could still affect when kernel updates become visible.

## Test/Build Signals
Kselftest skip messages distinguish unavailable kernel rseq from glibc ownership. A passing run completes `legacy_test` with valid `cpu_id_start` values before and during signal handling.
