# Research: sources/linux/tools/testing/selftests/bpf/benchs/bench_trigger.c

## Purpose
Benchmarks the overhead of many BPF trigger mechanisms, including syscall counting, kprobe/kretprobe, kprobe-multi, fentry/fexit/fmodret, tracepoint/raw tracepoint, uprobes, uretprobes, uprobe-multi, and USDT probes.

## Important APIs/data structures
`args.batch_iters` controls in-kernel trigger loop size. `trigger_ctx` holds the skeleton, usermode-counter flag, and optional driver program fd. `base_hits` provides per-thread user-space counters. Macro-generated `struct bench` registrations define the kernel and usermode benchmark matrix.

## Control flow
Setup paths open the skeleton, select autoloaded programs, set rodata, load, and attach using generic, kprobe-multi, uprobe, uprobe-multi, or USDT APIs. Producers either issue `getpgid`, run a BPF driver with `bpf_prog_test_run_opts`, or call weak noinline user-space target functions. Measurement drains user counters or BPF BSS hit buckets.

## Dependencies
Uses libbpf skeleton, kprobe-multi/uprobe/USDT attachment APIs, `trace_helpers.h` for kallsyms and uprobe offsets, `bpf_util.h`, and common hit/drop reporting.

## Integration points
`run_bench_trigger.sh` and `run_bench_uprobes.sh` select the exported `trig-*` names. The BPF object must provide all named programs and BSS hit arrays.

## Risks
Attachment availability depends on kernel features, BTF, architecture, and debug-kernel kallsyms filtering. The `nop5` and USDT variants are x86_64-only. Running `*-multi-all` can be expensive because it attaches to many kernel symbols.

## Test/build signals
Successful runs produce hit throughput summaries for selected `trig-*` tests. Setup failures usually identify missing skeleton load, failed attach, or kallsyms discovery problems.
