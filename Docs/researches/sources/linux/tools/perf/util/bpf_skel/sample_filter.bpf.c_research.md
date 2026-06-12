# Research: sources/linux/tools/perf/util/bpf_skel/sample_filter.bpf.c

## Purpose
BPF perf-event overflow filter that accepts or drops samples based on user-provided filter expressions over perf sample data and current UID/GID.

## Important APIs/data structures
- Maps: `filters`, `event_hash`, `idx_hash`, and `dropped`.
- `perf_get_sample()` extracts a requested sample term from `bpf_perf_event_data_kern`.
- Program `perf_sample_filter` returns 1 to keep a sample and 0 to drop it.

## Control flow
The program casts the perf event context to kernel context, optionally resolves a filter index from current TGID and representative event id, loads that filter array, then evaluates entries until `PBF_OP_DONE` or a failed predicate. Group begin/end implements OR-like grouped success. Dropped samples increment the `dropped` counter for the filter index.

## Dependencies
Uses BPF CO-RE, `bpf_cast_to_kern_ctx` ksym, `vmlinux.h`, and `sample-filter.h` enum/layout definitions.

## Integration points
Userspace attaches this to perf events and populates maps with filter expressions and event-id translations.

## Risks
Requires kernels with `perf_sample_data.sample_flags`; otherwise extraction returns zero. Missing sample bits force zero and may unexpectedly fail comparisons. `bpf_cast_to_kern_ctx` availability is required.

## Test/build signals
Static assertions check sample term bit alignment. Runtime tests should verify each operation, grouped filters, data source subfields, and dropped counters.
