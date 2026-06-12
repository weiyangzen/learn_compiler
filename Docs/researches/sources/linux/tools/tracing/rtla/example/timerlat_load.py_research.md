# Research: sources/linux/tools/tracing/rtla/example/timerlat_load.py

## Purpose
This Python script demonstrates a user-space timerlat workload. It pins itself to a requested CPU, optionally switches to FIFO priority, opens the per-CPU `timerlat_fd`, and performs repeated blocking activations plus synthetic I/O load so RTLA can measure user response latency.

## Important APIs/Data Structures
The script uses argparse arguments `cpu` and optional `--prio`, `os.sched_setaffinity()`, `os.sched_setscheduler()`, `/sys/kernel/tracing/osnoise/per_cpu/cpuN/timerlat_fd`, and `/dev/full`. Its main resources are `timerlat_fd` and `data_fd`.

## Control Flow
It parses arguments, sets CPU affinity, optionally sets SCHED_FIFO priority, opens the timerlat fd, opens `/dev/full`, then loops forever reading one byte from timerlat and 20 MiB from `/dev/full`. KeyboardInterrupt and I/O exceptions break the loop, then both fds are closed.

## Dependencies
It depends on Python 3, Linux scheduler APIs exposed through Python's `os` module, tracefs mounted at `/sys/kernel/tracing`, a running `timerlat -U` or equivalent user-space timerlat setup, and permissions for realtime priority and tracefs.

## Integration Points
The script complements RTLA timerlat's user workload mode. The timerlat tracer provides activation through `timerlat_fd`; RTLA uses those activations to measure IRQ, thread, and return-from-user latency.

## Risks
SCHED_FIFO priority can affect system responsiveness. Reading 20 MiB from `/dev/full` is synthetic and may not represent real workloads. The tracefs path is hardcoded to `/sys/kernel/tracing`; systems mounted elsewhere need adjustment. The script prints and exits on setup failures rather than trying fallback behavior.

## Test/Build Signals
No build is required. Runtime signals include successful affinity/priority setup, successful open of `timerlat_fd` after RTLA is started with user mode, and continuous loop execution until interrupted.
