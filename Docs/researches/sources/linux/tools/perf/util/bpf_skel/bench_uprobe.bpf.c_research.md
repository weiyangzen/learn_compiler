# Research: sources/linux/tools/perf/util/bpf_skel/bench_uprobe.bpf.c

## Purpose
Provides minimal BPF uprobe and uretprobe programs for perf's uprobe benchmark path.

## Important APIs/data structures
- Global counters `nr_uprobes` and `nr_uretprobes` track printk variants.
- Programs are `empty`, `trace_printk`, `empty_ret`, and `trace_printk_ret` in uprobe/uretprobe sections.

## Control flow
Empty probe programs return immediately. Printk variants increment a counter and emit a `bpf_trace_printk` message on entry or return probes.

## Dependencies
Uses `vmlinux.h` and BPF tracing macros `BPF_UPROBE`/`BPF_URETPROBE`.

## Integration points
Loaded by perf bench uprobe code to compare overhead of empty BPF probes versus trace-printing probes.

## Risks
`bpf_trace_printk` is intentionally expensive and unsuitable for normal measurement except as a benchmark case. Global counters are BPF globals and not externally synchronized beyond BPF execution semantics.

## Test/build signals
Build requires uprobe-capable BPF skeleton generation. Runtime signal is successful attachment and visible printk output for trace variants.
