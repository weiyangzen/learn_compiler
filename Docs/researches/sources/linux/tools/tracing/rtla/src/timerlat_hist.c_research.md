# Research: sources/linux/tools/tracing/rtla/src/timerlat_hist.c

## Purpose
`timerlat_hist.c` implements the `rtla timerlat hist` view. It records timer latency samples by CPU and context, then prints per-CPU histograms plus min, average, max, count, and overflow summaries. It supports both tracefs event consumption and the newer BPF-backed data path.

## Important APIs/Data Structures
`struct timerlat_hist_cpu` stores per-context IRQ, thread, and user histograms plus counters and summary accumulators. `struct timerlat_hist_data` owns the per-CPU array, bucket count, and bucket size. The public integration object is `timerlat_hist_ops`, a `struct tool_ops` wiring parse/init/config/enable/main/print/analyze/free callbacks.

## Control Flow
Argument parsing builds `struct timerlat_params`, defaults to BPF mode, and validates histogram options. `timerlat_init_hist()` allocates histograms and registers `timerlat_hist_handler()` for `ftrace:timerlat`. Runtime either enters `hist_main_loop()` for tracefs mode or waits on BPF threshold events, restarts tracing as needed, detaches BPF, pulls map data, and prints results.

## Dependencies
This file depends on RTLA common/timerlat helpers, `timerlat_aa`, `timerlat_bpf`, libtraceevent handlers, pthread/signal/getopt support, global `nr_cpus`, and trace sequence printing.

## Integration Points
Histogram samples come from `timerlat` trace records or BPF summary/histogram maps. Optional actions, trace output, stack format, CPU selection, cgroups, user/kernel timerlat workloads, DMA latency, and idle-state limits are delegated to shared RTLA helpers.

## Risks
Bucket sizing and entry limits directly affect memory use because three histograms are allocated for every CPU. Mixed mode is required when auto-analysis or trace output is enabled, so BPF-only assumptions can lose needed trace data. User data columns depend on `-u` or `-U`; hiding IRQ/thread columns can create confusing output if validation changes.

## Test/Build Signals
Build coverage comes through the RTLA tool build. Runtime validation requires root, a kernel with `timerlat`, tracefs, and optional BPF support. The shell RTLA tests exercise command behavior; unit tests cover shared parsing helpers used by this file.
