# Research: sources/linux/tools/perf/util/bpf_counter.c

## Purpose
Implements perf stat's BPF-backed counter strategies. It supports profiling existing BPF programs, shared bperf hardware counter aggregation, and dispatch to the cgroup-specific bperf implementation.

## Important APIs/data structures
- `struct bpf_counter` stores a generated skeleton pointer on `evsel->bpf_counter_list`.
- `struct bpf_counter_ops` implementations are `bpf_program_profiler_ops` and `bperf_ops`.
- Public wrappers are `bpf_counter__load`, `bpf_counter__enable`, `bpf_counter__disable`, `bpf_counter__read`, `bpf_counter__install_pe`, and `bpf_counter__destroy`.
- `set_max_rlimit()` raises `RLIMIT_MEMLOCK`; `bperf_trigger_reading()` runs a BPF program on a selected CPU using `BPF_PROG_TEST_RUN`.
- bperf shares `perf_event_attr` map entries through a pinned bpffs map and records leader link/map ids in `struct perf_event_attr_map_entry` from `perf/bpf_perf.h`.

## Control flow
`bpf_counter__load()` chooses a mode from `target->bpf_str`, cgroup expansion, `target->use_bpf`, or event-name matches. BPF program profiling opens a target program by id, discovers its BTF function name, attaches fentry/fexit profiler skeleton programs, installs per-CPU event fds, and sums `accum_readings`. bperf locks or creates the pinned attr map, reuses or reloads a shared leader raw tracepoint program, opens perf events system-wide, then loads a per-session follower program attached to the leader's `on_switch` fexit. Reads trigger the leader on each CPU before consuming follower `accum_readings`.

## Dependencies
Depends on libbpf, BPF/BTF kernel APIs, perf `evsel`, `evlist`, `target`, CPU/thread maps, counts, cgroups, and generated skeletons `bpf_prog_profiler`, `bperf_leader`, and `bperf_follower`.

## Integration points
Called by perf event open/read lifecycle through `evsel->bpf_counter_ops`. `evsel__open()` calls back into `bpf_counter__install_pe()` so leader/program maps receive perf event fds. Shares state with `bpf_counter_cgroup.c` through the exported `bperf_cgrp_ops`.

## Risks
Requires BTF on profiled BPF programs, raw tracepoint test-run support for accurate bperf reads, bpffs pinning and flock correctness, no event groups, and target modes limited to global, CPU, PID, or TGID. Static `filter_entry_cnt` is process-global and assumes one active bperf setup path at a time.

## Test/build signals
Build requires `HAVE_BPF_SKEL` generated skeletons and libbpf headers. Runtime signals include failures to load/attach skeletons, BTF name lookup errors, attr map compatibility checks, and warnings when raw tracepoint `BPF_PROG_TEST_RUN` is unavailable.
