# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_htab_mem.c

## Purpose
Implements the `htab-mem` benchmark for BPF hash-map memory behavior across overwrite, batched add/delete, and add/delete-on-different-CPU use cases.

## Important APIs/data structures
`struct htab_mem_use_case` maps user-facing use-case names to BPF program names and synchronization requirements. `struct htab_mem_ctx` holds the selected use case, skeleton, barriers, and cgroup fd. `bench_htab_mem_argp` exposes `--value-size`, `--use-case`, and `--preallocated`; `bench_htab_mem` registers the benchmark with the common runner.

## Control flow
argument parsing fills `args`, validation rejects odd producer counts for synchronized add/delete, setup joins `/htab_mem`, opens `htab_mem_bench.skel.h`, sizes and flags the `htab` map, enables only the selected BPF programs, loads, and attaches. Producer threads run add or delete actions depending on index and use barriers when needed. Measurement reads memory cgroup files plus BPF counters, and reporting prints throughput plus average and peak memory.

## Dependencies
Uses libbpf skeleton APIs, `bpf_util.h`, `cgroup_helpers.h`, pthread barriers, cgroup memory accounting files, and BPF map flags such as `BPF_F_NO_PREALLOC`.

## Integration points
The benchmark is selected by name `htab-mem` and is summarized by `run_bench_htab_mem.sh`. It depends on generated skeleton symbols from the companion BPF object and on the global `env` provided by `bench.h`.

## Risks
Results depend on cgroup v2 availability, memory accounting semantics, CPU count, producer affinity, and whether preallocation is enabled. Barrier allocation and cgroup setup failures abort the run. Regex consumers of the summary depend on the exact report text.

## Test/build signals
Builds only when the `htab_mem_bench` skeleton exists and libbpf headers are available. Runtime success is signaled by summary lines containing per-producer operations, memory usage, and peak memory usage without setup or attach errors.
