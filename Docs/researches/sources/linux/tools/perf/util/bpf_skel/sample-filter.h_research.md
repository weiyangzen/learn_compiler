# Research: sources/linux/tools/perf/util/bpf_skel/sample-filter.h

## Purpose
Defines the filter expression ABI shared by userspace perf sample filtering and the BPF perf-event filter program.

## Important APIs/data structures
- Limits: `MAX_FILTERS`, `MAX_IDX_HASH`, and `MAX_EVT_HASH`.
- `enum perf_bpf_filter_op` includes comparisons, bitwise AND, group delimiters, and done marker.
- `enum perf_bpf_filter_term` names sample fields and subfields such as TID parts, data source parts, UID, and GID.
- `struct perf_bpf_filter_entry` and `struct idx_hash_key` define map values/keys.

## Control flow
No executable flow; userspace serializes filter expressions into arrays of entries consumed by BPF.

## Dependencies
Included by `sample_filter.bpf.c` and corresponding userspace filter setup code outside this file list.

## Integration points
The BPF program reads arrays of `perf_bpf_filter_entry` from its `filters` map and optional per-event/per-tgid index maps.

## Risks
Enum ordering intentionally maps sample terms to `PERF_SAMPLE_*` bits; changes must preserve the static assertions in the BPF program. Fixed `MAX_FILTERS` bounds expression complexity.

## Test/build signals
Build-time static assertions in `sample_filter.bpf.c` catch sample-bit mapping drift. Runtime tests should cover grouped filters and sample subfields.
