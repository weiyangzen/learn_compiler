# Research: sources/linux/tools/perf/util/bpf_skel/bperf_cgroup.bpf.c

## Purpose
BPF-side implementation of cgroup-aware bperf counting. It reads shared perf events and aggregates deltas into per-cgroup per-event counters.

## Important APIs/data structures
- Maps: `events` perf-event-array, `cgrp_idx` cgroup-id to index hash, `prev_readings` per-CPU snapshots, and `cgrp_readings` per-cgroup output.
- Volatile rodata controls `num_events`, `num_cpus`, and `use_cgroup_v2`.
- Programs are `on_cgrp_switch` for cgroup-switch perf events and `trigger_read` for explicit raw tracepoint test runs.

## Control flow
On each trigger, it resolves current cgroup indices through v1 ancestry or v2 ancestor helper, loops up to `BPERF_CGROUP__MAX_EVENTS`, reads each CPU's perf event value, computes deltas from `prev_readings`, and if enabled adds the delta to each matched cgroup's aggregate slot.

## Dependencies
Uses BPF CO-RE reads for cgroup v1 layouts, `bpf_get_current_ancestor_cgroup_id` for v2, and event/map sizes configured by `bpf_counter_cgroup.c`.

## Integration points
Userspace attaches `on_cgrp_switch`, calls `trigger_read` via test-run before reads, fills event fds and cgroup id maps, and reads `cgrp_readings`.

## Risks
Verifier loop bounds are fixed by `BPERF_CGROUP__MAX_EVENTS` and `BPERF_CGROUP__MAX_LEVELS`. cgroup v1 layout differences rely on CO-RE checks. Lost triggers or unsupported test-run can produce stale readings.

## Test/build signals
The userspace loader includes a debug verifier test at max event count. Runtime validation should compare cgroup totals against normal perf stat for cgroup-filtered events.
