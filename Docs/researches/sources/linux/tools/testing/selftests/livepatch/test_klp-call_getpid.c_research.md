# Research: sources/linux/tools/testing/selftests/livepatch/test_klp-call_getpid.c

## Purpose
User-space stress helper that repeatedly invokes the `getpid` syscall until signaled.

## Important APIs/Data Structures
Uses `syscall(SYS_getpid)`, global stop flags, `SIGHUP` and `SIGINT` handlers, and an iteration counter.

## Control Flow
Installs signal handlers, loops calling `SYS_getpid` while `stop` is false, and prints the iteration count only when stopped by `SIGINT`.

## Dependencies
Depends on POSIX signals and syscall availability.

## Integration Points
Launched by `test-syscall.sh` so `test_klp_syscall` can observe specific PIDs transitioning through a patched syscall path.

## Risks
Uses simple non-atomic globals in signal handlers, acceptable for this short helper but intentionally minimal. Processes must be killed by the harness.

## Test/Build Signals
Build produces `test_klp-call_getpid`. Runtime success is sustained syscall activity and clean exit after signal.
