# Research: sources/linux/tools/testing/selftests/bpf/progs/test_stacktrace_build_id.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_stacktrace_build_id.c` collects stack traces with build-id information to verify stack map capture and user/kernel stack reporting behavior. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `oncpu` (`kprobe/urandom_read_iter`).
- maps `control_map` (BPF_MAP_TYPE_ARRAY), `stackid_hmap` (BPF_MAP_TYPE_HASH), `stackmap` (BPF_MAP_TYPE_STACK_TRACE), `stack_amap` (BPF_MAP_TYPE_ARRAY).
- types `bpf_stack_build_id`, `pt_regs`.
- globals `_license`.
- macros/constants `PERF_MAX_STACK_DEPTH`.

## Control Flow
The executable BPF entry points are `oncpu` in `kprobe/urandom_read_iter`. Control is event-driven from tracing/probe attachment sections and primarily records arguments, cookies, return values, or counters for user-space assertions. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `bpf/bpf_helpers.h`; BPF helpers or kfunc-style calls `bpf_get_stack`, `bpf_get_stackid`, `bpf_map_lookup_elem`, `bpf_map_update_elem`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Main risks are verifier rejection from imprecise bounds, helper availability changes, or harness expectations drifting from recorded globals/maps.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
