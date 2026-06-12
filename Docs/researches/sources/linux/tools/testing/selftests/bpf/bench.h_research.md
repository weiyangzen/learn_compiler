# Research: sources/linux/tools/testing/selftests/bpf/bench.h

## Purpose

`sources/linux/tools/testing/selftests/bpf/bench.h` defines the BPF benchmark framework ABI shared between the runner and individual benchmark modules.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `setup_libbpf`
- `hits_drops_report_progress`
- `hits_drops_report_final`
- `false_hits_report_progress`
- `false_hits_report_final`
- `ops_report_progress`
- `ops_report_final`
- `local_storage_report_progress`
- `local_storage_report_final`
- `grace_period_latency_basic_stats`
- `grace_period_ticks_basic_stats`
- `atomic_inc`

## Control Flow

The BPF framework initializes libbpf behavior, parses benchmark/test options, prepares BPF resources, starts worker threads or test programs, samples counters, and emits progress/final reports.

## Dependencies

It depends on libbpf, Linux BPF UAPI headers, generated skeletons where referenced, pthread/time/math/syscall support, and direct includes <stdlib.h>, <stdbool.h>, <linux/err.h>, <errno.h>, <unistd.h>, <bpf/bpf.h>, <bpf/libbpf.h>, <math.h>, <time.h>, <sys/syscall.h>, <limits.h>.

## Integration Points

It integrates with individual BPF benchmark modules through `struct bench`, with the BPF Makefile for skeleton generation and linkage, and with kselftest execution.

## Risks

Risks include verifier or kernel feature mismatches, missing host libraries, generated-header drift, CPU-affinity assumptions, and benchmark results that vary with scheduling or system load.

## Test and Build Signals

Build signals are successful BPF selftest/benchmark compilation and skeleton generation. Runtime signals include clean libbpf setup, valid benchmark selection, nonzero counters, and stable report output.
