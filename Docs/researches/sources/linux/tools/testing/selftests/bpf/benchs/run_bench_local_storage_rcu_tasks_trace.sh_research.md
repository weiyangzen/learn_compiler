# Research: sources/linux/tools/testing/selftests/bpf/benchs/run_bench_local_storage_rcu_tasks_trace.sh

## Purpose
Runs the long-duration local-storage RCU Tasks Trace benchmark after finding the kernel RCU tasks trace thread.

## Important APIs/data structures
Uses `pgrep rcu_tasks_trace_kthread` and passes the discovered pid to `./bench` as `--kthread_pid`.

## Control flow
It fails if the kthread pid is missing, then runs `./bench --nr_procs 15000 --kthread_pid $kthread_pid -d 600 --quiet local-storage-tasks-trace`.

## Dependencies
Requires the kernel thread to exist, `pgrep`, process capacity for 15000 workers, and the `local-storage-tasks-trace` benchmark.

## Integration points
Couples directly to `bench_local_storage_rcu_tasks_trace.c` argument names and workload assumptions.

## Risks
The unquoted empty-variable test can be brittle, and the run is heavy: 15000 processes for 600 seconds. Systems without the RCU tasks trace kthread cannot run it.

## Test/build signals
Success is a quiet 10-minute benchmark exit with no missing-kthread error or benchmark setup failure.
