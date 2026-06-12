# Research: sources/linux/tools/tracing/rtla/src/timerlat_u.c

## Purpose
`timerlat_u.c` supplies RTLA user-space timerlat workload processes. Instead of relying on kernel timerlat threads, it forks one `timerlatu/<cpu>` process per monitored CPU and has each process block on that CPU's `timerlat_fd`.

## Important APIs/Data Structures
The key public entry point is `timerlat_u_dispatcher(void *data)`. It consumes `struct timerlat_u_params`, which carries run/stop flags, CPU set, cgroup name, and optional scheduler attributes. Internally, `timerlat_u_main()` configures a single child process.

## Control Flow
The dispatcher allocates a PID array, forks for each selected CPU, names the child, and calls `timerlat_u_main()`. Each child pins itself to the CPU, applies default FIFO priority 95 or caller-provided `sched_attr`, optionally moves to a cgroup, opens `osnoise/per_cpu/cpuN/timerlat_fd` through tracefs, and reads until the fd breaks. The parent watches for child exit or `should_run` becoming false, kills remaining children, waits for them, sets `stopped_running`, and exits the pthread.

## Dependencies
It depends on pthreads, fork/wait/kill, `sched_setaffinity`, scheduler helpers from `utils.c`, cgroup helpers, tracefs file access, and global `nr_cpus`.

## Integration Points
Timerlat command files use this dispatcher when `--user-threads` is selected. The `stopped_running` flag feeds main-loop termination in top/hist logic.

## Risks
Children are killed with `SIGKILL`, so cleanup inside the child is minimal. Cgroup error handling returns through pthread paths and must preserve the success convention from `set_pid_cgroup()`. The `ready`/liveness protocol is simple shared memory with integer flags, so future concurrency changes need care.

## Test/Build Signals
Build coverage comes from RTLA compilation with tracefs support. Runtime requires root, online target CPUs, timerlat per-CPU fds, and permission to set realtime scheduling and cgroups.
