# Research: sources/linux/tools/testing/selftests/bpf/progs/timer_lockup.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/timer_lockup.c` tests BPF timer recursion/lockup prevention and callback scheduling constraints. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `timer1_prog` (`tc`), `timer2_prog` (`tc`).
- maps `timer1_map` (BPF_MAP_TYPE_ARRAY), `timer2_map` (BPF_MAP_TYPE_ARRAY).
- types `elem`.
- helpers/subprograms `timer_cb1`, `timer_cb2`.
- globals `_license`, `timer1_err`, `timer2_err`.

## Control Flow
The executable BPF entry points are `timer1_prog` in `tc`, `timer2_prog` in `tc`. Control alternates between BPF entry programs that initialize, start, cancel, or race timers and callbacks invoked asynchronously by the timer runtime. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `time.h`, `errno.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_map_lookup_elem`, `bpf_timer_cancel`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Timer callbacks depend on map-value lifetime, callback prototype correctness, and async cancellation semantics; some behavior is intentionally negative or regression-oriented; a successful load/run can indicate a broken test expectation.

## Test and Build Signals
build should emit executable BPF sections for 2 attach target(s); runtime signal is the expected negative or regression outcome asserted by the user-space selftest; the object declares a GPL license section for helpers that require GPL-compatible programs.
