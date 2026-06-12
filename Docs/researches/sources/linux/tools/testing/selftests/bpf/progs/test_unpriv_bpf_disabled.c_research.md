# Research: sources/linux/tools/testing/selftests/bpf/progs/test_unpriv_bpf_disabled.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_unpriv_bpf_disabled.c` checks behavior when unprivileged BPF is disabled by exposing loadable and intentionally constrained program cases. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `handle_perf_event` (`perf_event`).
- maps `array` (BPF_MAP_TYPE_ARRAY), `percpu_array` (BPF_MAP_TYPE_PERCPU_ARRAY), `hash` (BPF_MAP_TYPE_HASH), `percpu_hash` (BPF_MAP_TYPE_PERCPU_HASH), `perfbuf` (BPF_MAP_TYPE_PERF_EVENT_ARRAY), `ringbuf` (BPF_MAP_TYPE_RINGBUF), `prog_array` (BPF_MAP_TYPE_PROG_ARRAY).
- helpers/subprograms `sys_nanosleep_enter`.
- globals `perfbuf_val`, `ringbuf_val`, `test_pid`, `_license`.

## Control Flow
The executable BPF entry points are `handle_perf_event` in `perf_event`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`, `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_get_current_pid_tgid`, `bpf_perf_event_output`, `bpf_ringbuf_output`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
