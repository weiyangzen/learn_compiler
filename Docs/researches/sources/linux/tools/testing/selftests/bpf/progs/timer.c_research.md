# Research: sources/linux/tools/testing/selftests/bpf/progs/timer.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/timer.c` is the main BPF timer selftest object, covering timer init/set/cancel/start paths across map types and callback contexts. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `test1` (`fentry/bpf_fentry_test1`), `test_async_cancel_succeed` (`syscall`), `test2` (`fentry/bpf_fentry_test2`), `test3` (`fentry/bpf_fentry_test3`), `test4` (`fentry/bpf_fentry_test4`), `test5` (`fentry/bpf_fentry_test5`), `race` (`syscall`), `nmi_race` (`perf_event`), `nmi_update` (`perf_event`), `nmi_cancel` (`perf_event`).
- maps `hmap` (BPF_MAP_TYPE_HASH), `hmap_malloc` (BPF_MAP_TYPE_HASH), `array` (BPF_MAP_TYPE_ARRAY), `lru` (BPF_MAP_TYPE_LRU_HASH).
- types `hmap_elem`, `bpf_spin_lock`, `elem`, `test_mode`.
- helpers/subprograms `timer_cb1`, `BPF_PROG2`, `timer_error`, `timer_cb2`, `bpf_timer_test`, `timer_cb3`, `timer_cb_pinned`, `test_pinned_timer`, `race_timer_callback`, `update_self_callback`, `cancel_self_callback`, `test_common`.
- globals `_license`, `bss_data`, `abs_data`, `err`, `ok`, `test_hits`, `update_hits`, `cancel_hits`, `callback_check`, `callback2_check`, `pinned_callback_check`, `pinned_cpu`, `async_cancel`.
- macros/constants `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`, `ARRAY`, `HTAB`, `HTAB_MALLOC`, `LRU`.

## Control Flow
The executable BPF entry points are `test1` in `fentry/bpf_fentry_test1`, `test_async_cancel_succeed` in `syscall`, `test2` in `fentry/bpf_fentry_test2`, `test3` in `fentry/bpf_fentry_test3`, `test4` in `fentry/bpf_fentry_test4`, `test5` in `fentry/bpf_fentry_test5`, `race` in `syscall`, `nmi_race` in `perf_event`, `nmi_update` in `perf_event`, `nmi_cancel` in `perf_event`. Control alternates between BPF entry programs that initialize, start, cancel, or race timers and callbacks invoked asynchronously by the timer runtime. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `stdbool.h`, `errno.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`; local selftest headers `vmlinux.h`; BPF helpers or kfunc-style calls `bpf_get_smp_processor_id`, `bpf_ktime_get_boot_ns`, `bpf_map_delete_elem`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_printk`, `bpf_timer_cancel`, `bpf_timer_cancel_async`, `bpf_timer_init`, `bpf_timer_set_callback`, `bpf_timer_start`, `bpf_timer_test`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Timer callbacks depend on map-value lifetime, callback prototype correctness, and async cancellation semantics.

## Test and Build Signals
build should emit executable BPF sections for 10 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
