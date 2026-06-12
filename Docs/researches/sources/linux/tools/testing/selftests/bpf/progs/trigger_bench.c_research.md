# Research: sources/linux/tools/testing/selftests/bpf/progs/trigger_bench.c

## Purpose
This benchmark program provides multiple BPF attachment types that perform comparable small workloads. It is used to measure trigger overhead across uprobes, kprobes, fentry/fexit, tracepoints, raw tracepoints, fmod_ret, and USDT.

## Important APIs and Data Structures
`hits[MAX_CPUS]` is a per-CPU counter array indexed by `bpf_get_smp_processor_id() & CPU_MASK`. `stack_heap` is a map used as storage for stack trace collection. The helper set includes `bpf_get_smp_processor_id`, `bpf_get_stack`, `bpf_map_lookup_elem`, `bpf_get_numa_node_id`, and `bpf_modify_return_test_tp`.

## Control Flow
Shared helpers `inc_counter`, `do_stacktrace`, and `handle` implement the common benchmark payload. Most program sections call `handle`; empty multi-probe variants intentionally do little to measure attachment dispatch overhead. Driver sections call kernel helpers or kfunc-like test hooks to trigger nested measurement paths.

## Dependencies
The file depends on `vmlinux.h`, syscall numbers, libbpf tracing macros, `bpf_misc.h`, and USDT support. The named kernel targets must be available for optional sections.

## Integration Points
It integrates with `benchs/bench_trigger.c`, which attaches selected sections and reads counters. Optional section names allow the benchmark driver to choose supported attachment types.

## Risks
Benchmark signals are sensitive to CPU count, preemption, stack trace cost, and target availability. Counter indexing masks CPUs to 256 buckets by design.

## Test/Build Signals
Successful build and attach of the selected section are required. A rising per-CPU hit count is the runtime signal used by the benchmark.
