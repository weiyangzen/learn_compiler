# Research: sources/linux/tools/testing/selftests/seccomp/seccomp_benchmark.c

## Purpose
Measures and sanity-checks getpid syscall overhead under native execution, constant-action seccomp bitmap filters, and full seccomp filters.

## Important APIs/Data Structures
Important functions include `timing()`, `calibrate()`, `approx()`, `le()`, `compare()`, and `affinity()`. Main defines BPF filter programs with `struct sock_filter` and `struct sock_fprog` for bitmap-compatible and full-filter cases.

## Control Flow
Main prints system and BPF JIT settings, pins to a CPU, calibrates or reads sample count, times native getpid, enables no-new-privs, stacks two bitmap-compatible allow filters, then two full-filter cases, estimates entry and per-filter overhead, and emits seven kselftest comparisons with skip propagation when measurements overflow or bitmap assumptions fail.

## Dependencies
Depends on seccomp filter mode through `prctl(PR_SET_SECCOMP)`, classic BPF filter structs, `__NR_getpid`, CPU affinity APIs, kselftest output helpers, and `/proc/sys/net/core/bpf_jit_*` visibility.

## Integration Points
Built by the seccomp makefile and run as part of the seccomp selftest collection; useful for relative performance regression signals.

## Risks
Performance measurements are noisy and CPU/system-load sensitive. It uses `assert()` for critical syscalls, so disabled assertions would weaken failure detection. Some output contains Unicode pass/fail marks in source, but test logic uses kselftest results.

## Test/Build Signals
Pass is all planned comparisons accepted or deliberately skipped. Users can provide a sample count argument; otherwise calibration targets roughly 15 seconds of syscalls.
