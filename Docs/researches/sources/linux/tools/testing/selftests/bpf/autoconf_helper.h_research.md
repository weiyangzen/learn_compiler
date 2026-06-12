# Research: sources/linux/tools/testing/selftests/bpf/autoconf_helper.h

## Purpose

`sources/linux/tools/testing/selftests/bpf/autoconf_helper.h` bridges generated autoconf feature defines into C preprocessor symbols consumed by BPF selftests.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `the BPF selftest framework symbols in this file`

## Control Flow

The BPF framework initializes libbpf behavior, parses benchmark/test options, prepares BPF resources, starts worker threads or test programs, samples counters, and emits progress/final reports.

## Dependencies

It depends on libbpf, Linux BPF UAPI headers, generated skeletons where referenced, pthread/time/math/syscall support, and direct includes from the Makefile.

## Integration Points

It integrates with individual BPF benchmark modules through `struct bench`, with the BPF Makefile for skeleton generation and linkage, and with kselftest execution.

## Risks

Risks include verifier or kernel feature mismatches, missing host libraries, generated-header drift, CPU-affinity assumptions, and benchmark results that vary with scheduling or system load.

## Test and Build Signals

Build signals are successful BPF selftest/benchmark compilation and skeleton generation. Runtime signals include clean libbpf setup, valid benchmark selection, nonzero counters, and stable report output.
