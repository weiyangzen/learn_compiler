# Research: sources/linux/tools/testing/selftests/bpf/progs/bench_local_storage_create.c

## Purpose
Benchmarks or counts creation of task and socket local storage entries for a selected process.

## Important APIs/Data Structures
Defines `sk_storage_map`, `task_storage_map`, `struct storage`, counters `create_errs` and `create_cnts`, and filter `bench_pid`. Uses `bpf_task_storage_get`, `bpf_sk_storage_get`, and atomic counter increments.

## Control Flow
The `sched_process_fork` tp_btf program creates task storage for child tasks only when the parent tgid matches `bench_pid`. The sleepable LSM `socket_post_create` program creates socket storage for sockets created by `bench_pid` when `sock->sk` is available.

## Dependencies
Depends on `vmlinux.h`, `bpf_tracing_net.h`, BPF tracing/helper headers, task storage, socket storage, and LSM hook support.

## Integration Points
Integrates local storage map creation with benchmark workloads that fork tasks or create sockets.

## Risks
Counters are shared and updated atomically but interpretation depends on workload. Missing LSM or tp_btf support can reduce coverage.

## Test/Build Signals
Success is load/attach of the benchmark programs and increasing `create_cnts` or `create_errs` according to workload-generated forks and socket creations for `bench_pid`.
