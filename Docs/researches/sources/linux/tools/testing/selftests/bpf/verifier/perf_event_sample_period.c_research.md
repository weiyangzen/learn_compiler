# Research: sources/linux/tools/testing/selftests/bpf/verifier/perf_event_sample_period.c

## Purpose
This file verifies that `bpf_perf_event_data->sample_period` can be read at byte, half-word, word, and double-word granularities by perf event programs.

## Important APIs/Data Structures
The cases use `offsetof(struct bpf_perf_event_data, sample_period)`, `BPF_LDX_MEM` with `BPF_B`, `BPF_H`, `BPF_W`, and `BPF_DW`, `.prog_type = BPF_PROG_TYPE_PERF_EVENT`, and `.result = ACCEPT`.

## Control Flow
Each test initializes `r0`, reads one or more portions of `sample_period` from context register `r1`, and exits. Narrow-width tests read at offsets that remain within the 64-bit field; the double-word test reads the whole field.

## Dependencies
The file depends on the perf event context access table and the C layout of `struct bpf_perf_event_data`.

## Integration Points
It connects context field access validation to PERF_EVENT program type support and ensures subfield reads are permitted for a 64-bit context field.

## Risks
Field layout or access policy changes can alter expected offsets. Because all cases accept, this file will not catch overly permissive writes or out-of-field reads.

## Test/Build Signals
All four cases should be accepted for `BPF_PROG_TYPE_PERF_EVENT`.
