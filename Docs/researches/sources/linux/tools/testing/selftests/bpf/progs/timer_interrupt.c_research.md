# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_interrupt.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/timer_interrupt.c` tests BPF timer behavior from interrupt and perf-event style contexts. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `test_timer_interrupt` (`fentry/bpf_fentry_test1`).
- maps `array` (BPF_MAP_TYPE_ARRAY).
- types `elem`.
- helpers/subprograms `timer_in_interrupt`, `BPF_PROG`.
- globals `_license`, `preempt_count`, `in_interrupt`, `in_interrupt_cb`.
- macros/constants `CLOCK_MONOTONIC`.

## Control Flow
The executable BPF entry points are `test_timer_interrupt` in `fentry/bpf_fentry_test1`. Control alternates between BPF entry programs that initialize, start, cancel, or race timers and callbacks invoked asynchronously by the timer runtime. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`, `bpf_experimental.h`; BPF helpers or kfunc-style calls `bpf_in_interrupt`, `bpf_map_lookup_elem`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Timer callbacks depend on map-value lifetime, callback prototype correctness, and async cancellation semantics.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
