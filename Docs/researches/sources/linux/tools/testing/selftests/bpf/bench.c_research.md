# Research: sources/linux/tools/testing/selftests/bpf/bench.c

## Purpose

`sources/linux/tools/testing/selftests/bpf/bench.c` implements the generic BPF benchmark runner, command-line parsing, timer-driven measurement, thread orchestration, CPU affinity, and reporting helpers.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `libbpf_print_fn`
- `setup_libbpf`
- `false_hits_report_progress`
- `false_hits_report_final`
- `hits_drops_report_progress`
- `grace_period_latency_basic_stats`
- `grace_period_ticks_basic_stats`
- `hits_drops_report_final`
- `ops_report_progress`
- `ops_report_final`
- `local_storage_report_progress`
- `local_storage_report_final`

## Control Flow

The BPF framework initializes libbpf behavior, parses benchmark/test options, prepares BPF resources, starts worker threads or test programs, samples counters, and emits progress/final reports.

## Dependencies

It depends on libbpf, Linux BPF UAPI headers, generated skeletons where referenced, pthread/time/math/syscall support, and direct includes <argp.h>, <linux/compiler.h>, <sys/time.h>, <sched.h>, <fcntl.h>, <pthread.h>, <sys/sysinfo.h>, <signal.h>, "bench.h", "bpf_util.h", "testing_helpers.h".

## Integration Points

It integrates with individual BPF benchmark modules through `struct bench`, with the BPF Makefile for skeleton generation and linkage, and with kselftest execution.

## Risks

Risks include verifier or kernel feature mismatches, missing host libraries, generated-header drift, CPU-affinity assumptions, and benchmark results that vary with scheduling or system load.

## Test and Build Signals

Build signals are successful BPF selftest/benchmark compilation and skeleton generation. Runtime signals include clean libbpf setup, valid benchmark selection, nonzero counters, and stable report output.
