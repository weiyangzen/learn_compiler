# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_local_storage_rcu_tasks_trace.c

## Purpose
Benchmarks task local-storage deletion behavior under RCU Tasks Trace pressure, using many child processes and the kernel `rcu_tasks_trace_kthread`.

## Important APIs/data structures
Arguments include process count, loop count, and target kthread pid. The context stores the `local_storage_rcu_tasks_trace_bench` skeleton and process-tracking state. The exported benchmark is `bench_local_storage_tasks_trace`.

## Control flow
Argument parsing validates numeric parameters. Setup loads and attaches the BPF skeleton, records the kernel thread tick baseline, starts many worker processes that sleep and loop, and configures BPF state. Producers drive the workload; measurement drains BPF hits and checks task-trace kthread ticks. Progress and final reports summarize operation rate and kthread activity.

## Dependencies
Uses libbpf skeleton APIs, `prctl`, signals, process management, `/proc` data for kthread scheduling ticks, and the common benchmark runner.

## Integration points
Invoked by `run_bench_local_storage_rcu_tasks_trace.sh`, which discovers `rcu_tasks_trace_kthread` with `pgrep` and runs this benchmark for a long duration with `--quiet`.

## Risks
Strongly environment-sensitive: it requires the named kernel thread, permission to inspect it, and enough process capacity for the requested `--nr_procs`. Kernel RCU implementation changes directly affect the measured signal.

## Test/build signals
The script treats absence of `rcu_tasks_trace_kthread` as a hard error. Runtime health is indicated by progress/final summaries without failed process creation, attach failures, or missing kthread tick data.
