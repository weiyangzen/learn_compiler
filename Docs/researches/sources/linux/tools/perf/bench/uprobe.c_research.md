# Research: sources/linux/tools/perf/bench/uprobe.c

## Purpose

This file implements `perf bench uprobe` benchmarks for measuring the overhead of attaching BPF uprobes or uretprobes to libc `usleep`. It compares a baseline loop against empty and `trace_printk` BPF programs on entry and return probes.

## Important APIs and Data Structures

`enum bench_uprobe` names the benchmark variants: baseline, empty uprobe, trace_printk uprobe, empty uretprobe, and trace_printk uretprobe. `loops` is controlled by `--loop`. When `HAVE_BPF_SKEL` is enabled, `struct bench_uprobe_bpf *skel` owns the generated BPF skeleton from `bpf_skel/bench_uprobe.skel.h`.

`bench_uprobe__setup_bpf_skel()` opens, loads, and attaches the selected BPF program to `libc.so.6` function `usleep` through `bpf_program__attach_uprobe_opts()`. `bench_uprobe__teardown_bpf_skel()` destroys the skeleton. `bench_uprobe_format__default_fprintf()` prints totals and tracks static baseline and previous runtimes.

## Control Flow

`bench_uprobe()` parses options, attaches the selected BPF probe unless running baseline, times a loop of `usleep(1000)`, converts elapsed nanoseconds to microseconds, prints output according to `bench_format`, and tears down the BPF skeleton. The public wrapper functions call `bench_uprobe()` with the desired enum value.

When BPF skeleton support is not compiled in, setup and teardown are stubs, so non-baseline benchmarks run without actually attaching probes.

## Dependencies

The file depends on perf bench globals, parse-options, Linux time constants, `clock_gettime()`, `usleep()`, and optionally libbpf skeleton support plus the generated `bench_uprobe` skeleton. It assumes `libc.so.6` and a symbol named `usleep` are valid attach targets.

## Integration Points

The wrapper functions are registered by `builtin-bench.c` in the `uprobe` collection. The implementation relies on build-time `HAVE_BPF_SKEL` configuration and the perf bench global output format. It is also tied to the BPF program definitions generated for the bench skeleton.

## Risks

Without `HAVE_BPF_SKEL`, non-baseline benchmarks silently become baseline-like measurements. Attaching to `libc.so.6` by soname and `usleep` by function name can fail depending on library resolution, symbol visibility, permissions, or BPF support. The default formatter stores baseline and previous timings in static variables, so comparisons are meaningful only within one process invocation sequence.

## Test and Build Signals

Build signals include whether `HAVE_BPF_SKEL` is defined and whether `bpf_skel/bench_uprobe.skel.h` is generated. Runtime checks include `perf bench uprobe baseline --loop 10` and non-baseline variants such as `perf bench uprobe empty --loop 10` on a system with libbpf and sufficient permissions. Default output should include total microseconds and per-operation microseconds, with deltas after a baseline has been printed.
