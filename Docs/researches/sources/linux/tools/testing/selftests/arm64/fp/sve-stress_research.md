# Research: sources/linux/tools/testing/selftests/arm64/fp/sve-stress

## Purpose
Shell stress wrapper for `sve-test`. It starts many SVE register-integrity loops and repeatedly sends them `SIGUSR1`.

## Important APIs/Data Structures
Uses shell variables `NR_CPUS`, `pids`, and `logs`, plus `cleanup()` and `interrupt()` handlers. It relies on `nproc`, `mktemp`, `kill`, and `wait`.

## Control Flow
The script traps `INT`, `TERM`, and `EXIT`, starts `NR_CPUS * 4 + 1` copies of `./sve-test`, waits ten seconds for startup, then starts an infinite signal loop. Cleanup kills all tracked PIDs, waits, prints logs, and removes temporary files.

## Dependencies
Requires bash and a built `./sve-test`. The child test must handle `SIGUSR1` safely.

## Integration Points
Provides a simple stress mode around the assembly SVE context-switch test; `fp-stress.c` is the richer C orchestrator for mixed FP workloads.

## Risks
The signal loop is CPU-intensive and has no built-in timeout. Unlike `fpsimd-stress`, this script does not install a `CHLD` trap, so unexpected child exits are observed through `wait`.

## Test/Build Signals
No build step. A normal interrupted run exits 0 through cleanup; otherwise `wait` completion falls through to exit 1.
