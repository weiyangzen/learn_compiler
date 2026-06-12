# Research: sources/linux/tools/perf/util/bpf_counter_cgroup.c

## Purpose
Implements BPF-assisted perf stat counting for expanded cgroup events, sharing one set of perf events and aggregating readings per cgroup.

## Important APIs/data structures
- `cgrp_switch_attr` opens `PERF_COUNT_SW_CGROUP_SWITCHES` events.
- Global `skel` is a `bperf_cgroup_bpf` skeleton and `cgrp_switch` is the software event evsel used for attachment.
- `setup_rodata()` sizes BPF maps and sets `num_cpus`, `num_events`, and cgroup v2 mode.
- Exports `struct bpf_counter_ops bperf_cgrp_ops`.

## Control flow
`bperf_cgrp__load()` loads the skeleton once for the whole evlist. `bperf_load_program()` sizes maps, attaches `on_cgrp_switch` to each CPU's cgroup-switch event, opens one non-cgroup copy of each leader event, writes event fds into the BPF `events` map, and maps cgroup ids to indices. Enable/disable synchronize counters with `trigger_read`, toggle `skel->bss->enabled`, and read pulls `cgrp_readings` into each evsel's counts.

## Dependencies
Uses perf cgroup utilities, CPU maps, evlist/evsel, libbpf, generated `bperf_cgroup.skel.h`, and `bperf_trigger_reading()`/`set_max_rlimit()` from `bpf_counter.c`.

## Integration points
Selected by `bpf_counter__load()` when cgroup events are expanded and BPF is requested. It updates every evsel in the evlist from one shared skeleton, and the cgroup-switch evsel lifetime owns attached perf-event links.

## Risks
Assumes `evlist_size` is divisible by `nr_cgroups`, cgroup ids can be read, and the total event count fits `BPERF_CGROUP__MAX_EVENTS`. Debug builds include a max-events verifier test because verifier limits are a known constraint.

## Test/build signals
Load failures, cgroup-switch open/attach failures, map lookup errors, and raw tracepoint test-run warnings are the main runtime signals. Requires generated cgroup skeleton and cgroup switch software counter support.
