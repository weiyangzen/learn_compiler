# Research: sources/linux/tools/perf/util/bpf-filter.c

## Purpose
Implements perf's generic BPF sample filter runtime. Parsed filter expressions are converted into fixed map entries used by a BPF skeleton program that accepts or drops perf samples.

## Important APIs/Data Structures
Public APIs are `perf_bpf_filter__parse()`, `perf_bpf_filter__prepare()`, `perf_bpf_filter__destroy()`, `perf_bpf_filter__lost_count()`, `perf_bpf_filter__pin()`, and `perf_bpf_filter__unpin()`. `struct perf_bpf_filter_expr` is declared in the header. Internal `struct pinned_filter_idx` tracks a filter slot in shared pinned maps. `sample_table` maps filter terms to required `PERF_SAMPLE_*` flags and user-facing option hints.

## Control Flow
Parsing first checks CAP_BPF or existing pinned filter maps, scans the filter string with flex, and parses it with bison. Prepare converts expressions into `perf_bpf_filter_entry` array elements, validates required sample flags, and then chooses one of two attach modes. Root/system-wide mode loads a private BPF skeleton, writes filter entry 0, and attaches it to each perf event fd. Non-root per-task mode writes an available slot in pinned `filters`, populates `event_hash` and `idx_hash`, resets the pinned `dropped` count, and attaches the pinned program fd through `PERF_EVENT_IOC_SET_BPF`.

## Dependencies
It depends on libbpf skeletons for `sample_filter`, BPF syscalls, perf capabilities, evsel fd arrays, target mode, thread maps, procfs, and generated flex/bison headers from `bpf-filter.l` and `bpf-filter.y`.

## Integration Points
Perf record uses this path when sample filters are requested. It integrates with evsel-owned filter lists, target selection, pinned BPF filesystem objects under `perf_filter`, and lost-sample reporting through the BPF `dropped` map.

## Risks
Pinned-map cleanup is global to `pinned_filters`, so failures must unwind every slot. Non-root mode depends on root pre-pinning maps with permissive modes. `create_idx_hash()` converts tids to tgids through `/proc`, so short-lived tasks can be skipped. Group expressions are flattened and nested groups are not supported.

## Test/Build Signals
Build requires BPF skeleton generation, flex/bison outputs, libbpf, and `HAVE_BPF_SKEL`. Runtime signals include parse failures for missing sample flags, successful pin/unpin under BPF fs, successful attachment to every event fd, and increasing `perf_bpf_filter__lost_count()` when samples are dropped.
