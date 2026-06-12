# Research: sources/linux/tools/perf/util/evsel.h

## Purpose
`evsel.h` is the public perf-util interface for `struct evsel`, the event-selector wrapper around libperf's `struct perf_evsel`. It exposes the selector state used by perf commands and declares the lifecycle, configuration, opening, sampling, grouping, naming, and error-handling APIs implemented primarily in `evsel.c`.

## Important APIs and Data Structures
- `struct evsel` embeds `struct perf_evsel core` and adds perf-tool state: event names, tracepoint identifiers, filters, scales, units, cgroups, metric metadata, config terms, counts, stats, BPF handles, sample layout positions, group state, PMU pointer, fallback flags, and tool-event start times.
- `struct perf_missing_features` records kernel/per-PMU capabilities that have to be disabled or reported.
- Lifecycle declarations include `evsel__new_idx`, `evsel__new`, `evsel__clone`, `evsel__init`, `evsel__exit`, `evsel__delete`, and `evsel__set_priv_destructor`.
- Configuration/open declarations include `evsel__config`, `evsel__config_callchain`, `evsel__open`, `evsel__prepare_open`, `evsel__close`, `evsel__enable`, `evsel__disable`, and filter append/set helpers.
- Sample declarations include `evsel__parse_sample`, `evsel__parse_sample_timestamp`, tracepoint field helpers, `evsel__id_hdr_size`, and `evsel__bitfield_swap_branch_flags`.
- Group and iteration macros include `for_each_group_member`, `for_each_group_evsel`, `evsel__leader`, `evsel__set_leader`, and group predicate helpers.

## Control Flow
Callers allocate or receive an evsel, configure its `perf_event_attr`, then use the inline helpers and declared functions to open descriptors and parse samples. The header’s inline predicates are intentionally lightweight checks over `core.attr`, `core.leader`, sample bits, and synthesized sample types. Group iteration macros assume an evlist-ordered sequence where members follow their leader and share the same `core.leader` pointer.

## Dependencies
The header includes Linux list and perf-event ABI headers, libperf public/internal evsel headers, PMU declarations, and `symbol_conf` for group display behavior. It forward-declares many heavier types (`evlist`, `target`, `perf_sample`, `perf_session`, `callchain_param`, `hashmap`, BPF skeletons) to keep include costs controlled.

## Integration Points
This is the common contract for perf record, stat, report, script, tracepoint, BPF counter, metric, auxtrace, and PMU code. Any code that needs to inspect event identity, sample layout, group structure, counters, or user-visible event naming includes this header.

## Risks
`struct evsel` is broad and manually managed, so new fields must be reflected in clone/free paths. Many inline helpers read raw `perf_event_attr` bits, so semantic changes in `evsel.c` or kernel ABI flags can require header updates. Group iteration macros depend on list ordering and can misbehave if callers mutate evlist membership while iterating.

## Test and Build Signals
Compile failures in many perf commands quickly expose signature or struct layout changes. Runtime signals include event grouping, metric aggregation, BPF counting, tracepoint decoding, and sample parsing tests. Changes to this header should be built across configurations that enable and disable optional libtraceevent and BPF features.
