# Research: sources/linux/tools/perf/bench/syscall.c

## Purpose

This file implements the syscall benchmark family under `perf bench syscall`. It measures repeated calls to cheap process syscalls (`getppid`, `getpgid`) and heavier process-management operations (`fork`, `execve` through `/bin/true`).

## Important APIs and Data Structures

The single global option is `loops`, parsed by `--loop`. `bench_syscall_common()` is the shared benchmark engine parameterized by syscall number. `test_fork()` forks and waits for a child that exits immediately. `test_execve()` forks, has the child execute `/bin/true`, and waits for completion.

Public entry points are `bench_syscall_basic()`, `bench_syscall_getpgid()`, `bench_syscall_fork()`, and `bench_syscall_execve()`.

## Control Flow

`bench_syscall_common()` sets default loop counts based on syscall cost: ten million for lightweight calls and ten thousand for `fork`/`execve`. It then parses `--loop`, records start time, runs the selected syscall action in a loop, records stop time, maps the syscall number to a display name, and prints either verbose metrics or simple elapsed seconds based on `bench_format`.

The wrapper functions pass `__NR_getppid`, `__NR_getpgid`, `__NR_fork`, or `__NR_execve` to the common function.

## Dependencies

The file depends on perf bench globals, parse-options, standard process APIs, `sys/syscall.h`, `fork()`, `execve()`, `waitpid()`, and `gettimeofday()`. It locally defines `__NR_fork` as `-1` when missing so the fork benchmark can still be represented on architectures without that syscall number.

## Integration Points

The four exported functions are registered in `builtin-bench.c` under `syscall/basic`, `syscall/getpgid`, `syscall/fork`, and `syscall/execve`. Global formatting comes from `perf bench -f`.

## Risks

`test_fork()` and `test_execve()` terminate the process on errors. The `__NR_execve` switch case lacks an explicit `break`, but it falls through to the `default` empty case, so behavior is benign but easy to misread. `/bin/true` is hard-coded and must exist for the exec benchmark. Heavy benchmarks can create large process churn if loop counts are raised.

## Test and Build Signals

Build coverage requires the process-control headers and perf bench declarations. Runtime smoke tests include `perf bench syscall basic --loop 1000`, `perf bench syscall getpgid --loop 1000`, `perf bench syscall fork --loop 10`, and `perf bench syscall execve --loop 10`. Expected default output includes executed call count, total time, usec/op, and ops/sec.
