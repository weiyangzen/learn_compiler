# Research: sources/linux/tools/perf/util/record.c

## Purpose
`record.c` configures perf record event lists and record options. It applies evsel configuration, handles group leader sampling semantics, selects sample-id behavior, validates and throttles sample frequency, probes whether an event can be selected, and parses frequency option text.

## Important APIs/data structures
Public functions are `evlist__config`, `record_opts__config`, `evlist__can_select_event`, and `record__parse_freq`. Internal helpers include `evsel__read_sampler`, `evsel__config_term_mask`, `evsel__config_leader_sampling`, `get_max_rate`, and `record_opts__config_freq`.

## Control flow
`evlist__config` first disables inheritance when no user CPU is selected, configures each evsel through `evsel__config`, enables `comm_exec` for tracking events when supported, then performs a second pass to adjust leader-sampling groups. If auxtrace, sample identifiers, or heterogeneous sample types require robust id matching, it enables sample-id/sample-identifier support and sets id positions.

Frequency configuration reconciles user frequency and period options, rejects simultaneous use, derives `default_interval`, reads `/proc/sys/kernel/perf_event_max_sample_rate`, and either errors in strict mode or throttles values above the kernel maximum. Event selection creates a temporary evlist, parses an event string, chooses an appropriate CPU, and calls `perf_event_open`, retrying with pid 0 when system-wide access is denied for pid -1.

## Dependencies
The file depends on core perf evlist/evsel configuration, parse-events, sysctl reading, perf_event_open wrappers, CPU maps, target options, topdown and memory aux event helpers, and command-option parsing.

## Integration points
It is used by `perf record` and Python bindings that call `evlist__config`. It shapes perf_event_attr fields before file descriptors are opened and influences downstream sample parsing through sample types and id positions.

## Risks
Leader sampling rules are subtle for AUX events, topdown, and memory-load aux events; wrong sampler selection can disable the wrong group member or produce inconsistent sample types. Frequency throttling changes user intent unless strict mode is set. `evlist__can_select_event` can have permission-dependent results and opens a real perf fd as a probe.

## Test/build signals
Signals include record option tests for `-F`, period, `--strict-freq`, mixed sample types, group sampling with auxtrace events, event-open probing under different perf_event_paranoid settings, and successful id-position parsing in perf.data.
