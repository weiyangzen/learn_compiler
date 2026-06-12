# Research: sources/linux/tools/perf/bench/sched-pipe.c

## Purpose

This file implements the `perf bench sched pipe` benchmark. It measures round-trip pipe handoff latency between two execution contexts, either two processes by default or two pthreads with `--threaded`. It can run blocking or nonblocking pipe operations and can optionally place the sender and receiver into two named cgroups.

## Important APIs and Data Structures

`struct thread_data` carries each participant's index, pipe read/write descriptors, optional epoll state, cgroup failure status, and pthread handle. Global options include `loops`, `threaded`, `nonblocking`, `cgrp_names[2]`, and `cgrps[2]`.

Command-line parsing is defined by `options`: `--nonblocking`, `--loop`, `--threaded`, and `--cgroups SEND,RECV`. `parse_two_cgroups()` splits the cgroup option into the two stored names. `enter_cgroup()` opens the target cgroup and writes either the process id or thread id to `cgroup.procs`, `cgroup.threads`, or the v1 `tasks` fallback.

`read_pipe()` hides blocking versus epoll-assisted nonblocking reads. `worker_thread()` is the common worker body used for both pthreads and forked processes.

## Control Flow

`bench_sched_pipe()` parses options, creates two pipes with `pipe2()`, records start time, and initializes two `thread_data` entries so each side writes to one pipe and reads from the other. In threaded mode it creates and joins two pthreads. In process mode it forks one child, runs one worker in the child and the other in the parent, then waits for child exit.

Each worker optionally enters its configured cgroup, initializes epoll if nonblocking mode is active, and loops `loops` times performing a write followed by a read. The benchmark computes elapsed wall-clock time with `gettimeofday()` and prints either the default verbose metrics or the simple elapsed seconds format according to the global `bench_format`.

## Dependencies

The file depends on perf bench globals from `bench.h`, cgroup helpers from `util/cgroup.h`, filesystem lookup from `<api/fs/fs.h>`, Linux time constants, pthreads, pipes, epoll, fork/wait, and direct `syscall(__NR_gettid)` for thread cgroup placement.

## Integration Points

`bench_sched_pipe()` is exported through `bench.h` and is registered by `builtin-bench.c` as the `sched/pipe` benchmark. Its output format is controlled by the global `bench_format` set by `perf bench -f`. Its cgroup behavior depends on perf's `struct cgroup` abstraction and the mounted cgroup filesystem layout.

## Risks

The code uses `BUG_ON()` for runtime I/O and setup failures, so many environment problems abort rather than returning structured errors. Nonblocking mode assumes epoll creation and registration succeed. Cgroup handling only reports failure after workers have run, and process mode does not propagate a child cgroup failure except through the shared benchmark structure in the parent for the parent-side worker. Timing uses wall-clock time and can be affected by scheduler noise.

## Test and Build Signals

Build coverage requires pthread, epoll, cgroup helper, and `pipe2()` availability. Runtime smoke tests are `perf bench sched pipe`, `perf bench sched pipe --threaded`, and `perf bench sched pipe --nonblocking`. Cgroup paths need a prepared cgroup hierarchy and sufficient permissions. Output should include total time, usec/op, and ops/sec in default format or only elapsed time in simple format.
