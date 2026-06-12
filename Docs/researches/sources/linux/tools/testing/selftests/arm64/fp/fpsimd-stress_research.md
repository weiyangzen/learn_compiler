# Research: sources/linux/tools/testing/selftests/arm64/fp/fpsimd-stress

## Purpose
Shell stress wrapper for `fpsimd-test`. It launches many FPSIMD assembly test instances and continuously sends them `SIGUSR1` to exercise signal-return and context-switch paths.

## Important APIs/Data Structures
Uses shell variables `NR_CPUS`, `pids`, and `logs`. Functions `cleanup()`, `interrupt()`, and `child_died()` manage child processes and temporary log files. It uses `nproc`, `mktemp`, `kill`, `wait`, and shell traps.

## Control Flow
The script installs traps for `INT`, `TERM`, `EXIT`, and `CHLD`, starts `NR_CPUS * 4 + 1` copies of `./fpsimd-test` with per-child logs, waits ten seconds for startup, then starts an infinite loop sending `SIGUSR1` to all child PIDs. Normal interrupts clean children and exit 0; child death triggers cleanup and exit 1.

## Dependencies
Depends on bash, coreutils, and a built `./fpsimd-test` binary in the current directory. It assumes signals are handled by the assembly test.

## Integration Points
Provides a manual or kselftest-invoked stress mode around the lower-level FPSIMD context-switch test.

## Risks
The signal loop has no sleep and can consume CPU aggressively. `CHLD` is treated as failure, so intentional child exit before cleanup fails the run. Log files are temporary and only printed during cleanup.

## Test/Build Signals
No compile step. Success is an externally interrupted run with cleanup exit 0; unexpected child termination exits 1 after printing captured logs.
