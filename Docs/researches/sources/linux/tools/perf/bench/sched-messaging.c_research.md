# Research: sources/linux/tools/perf/bench/sched-messaging.c

## Purpose
This file implements the scheduler messaging benchmark derived from hackbench. It measures IPC and scheduling overhead by creating groups of senders and receivers that exchange fixed-size messages over pipes or Unix socketpairs, using either processes or threads.

## Important APIs/Data Structures
- `bench_sched_messaging()` is the entry point.
- `struct sender_context` stores output fds and start synchronization fds for a sender group.
- `struct receiver_context` stores one input fd pair, packet count, and start synchronization fds.
- `union messaging_worker` stores either a pthread id or child pid.
- Global sender/receiver context lists track allocations for cleanup.

## Control Flow
The entry point parses options, allocates the worker table, creates ready and wake fd pairs, installs kill-on-signal handlers for process mode, and builds `num_groups`. Each group creates 20 receiver contexts and workers, each with its own fd pair, then creates 20 sender workers that share a sender context containing all receiver write fds. Every worker calls `ready()` to signal readiness and block on the wake fd. The parent waits for all readiness bytes, records start time, writes one byte to release all workers, reaps threads or child processes, records stop time, prints total elapsed time in default or simple format, and frees contexts.

## Dependencies
The benchmark depends on pthreads, fork/wait, pipes or Unix socketpairs, poll, Linux list helpers, parse-options, time constants, signals, and `bench.h` formatting globals.

## Integration Points
`bench_sched_messaging()` is declared in `bench.h` and selected by the perf bench sched messaging command. It uses `bench_format` for output mode and local process/thread abstractions to share most logic across modes.

## Risks
The signal handler kills entries in `worker_tab` as pids, so it is installed only in process mode. Sender contexts are shared by multiple sender workers; they are freed after all workers complete. Pipe/socket fd ownership differs between process and thread mode, so close behavior must stay aligned. The fixed group size of 20 senders and 20 receivers shapes all result interpretation.

## Test/Build Signals
Build requires pthread, socket, pipe, poll, and Linux list support. Runtime signals include successful default process/socketpair runs, `--thread`, `--pipe`, different group and loop counts, and output in default/simple bench formats.
