# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_crash.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/timer_crash.c` contains a timer crash/regression reproducer focused on timer initialization and callback lifetime rules. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `sys_enter` (`fentry/do_nanosleep`).
- maps `amap` (BPF_MAP_TYPE_ARRAY), `hmap` (BPF_MAP_TYPE_HASH).
- types `map_elem`, `bpf_spin_lock`.
- globals `pid`, `crash_map`, `_license`.

## Control Flow
The executable BPF entry points are `sys_enter` in `fentry/do_nanosleep`. Control alternates between BPF entry programs that initialize, start, cancel, or race timers and callbacks invoked asynchronously by the timer runtime. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_current_task_btf`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_timer_cancel`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Timer callbacks depend on map-value lifetime, callback prototype correctness, and async cancellation semantics; some behavior is intentionally negative or regression-oriented; a successful load/run can indicate a broken test expectation.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is the expected negative or regression outcome asserted by the user-space selftest; the object declares a GPL license section for helpers that require GPL-compatible programs.
