# Research: sources/linux/tools/testing/selftests/bpf/progs/test_spin_lock_fail.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_spin_lock_fail.c` contains intentionally invalid spin-lock patterns used as verifier-negative cases for BPF lock rules. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `lock_id_kptr_preserve` (`?tc`), `lock_id_global_zero` (`?tc`), `lock_id_mapval_preserve` (`?tc`), `lock_id_innermapval_preserve` (`?tc`), `test` (`?tc`), `lock_id_mismatch_mapval_mapval` (`?tc`), `lock_id_mismatch_innermapval_innermapval1` (`?tc`), `lock_id_mismatch_innermapval_innermapval2` (`?tc`), `lock_global_subprog_call1` (`?tc`), `lock_global_subprog_call2` (`?tc`), plus 3 more.
- types `foo`, `bpf_spin_lock`, `array_map`.
- helpers/subprograms `global_subprog`, `static_subprog_call_global`.
- globals `_license`.
- macros/constants `CHECK`.

## Control Flow
The executable BPF entry points are `lock_id_kptr_preserve` in `?tc`, `lock_id_global_zero` in `?tc`, `lock_id_mapval_preserve` in `?tc`, `lock_id_innermapval_preserve` in `?tc`, `test` in `?tc`, `lock_id_mismatch_mapval_mapval` in `?tc`, `lock_id_mismatch_innermapval_innermapval1` in `?tc`, `lock_id_mismatch_innermapval_innermapval2` in `?tc`, `lock_global_subprog_call1` in `?tc`, `lock_global_subprog_call2` in `?tc`, plus 3 more section entries. Control is organized around lookup or local-storage acquisition, entering a spin-locked critical section, mutating protected fields, and releasing the lock before return. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`; local selftest headers `vmlinux.h`, `bpf_experimental.h`; BPF helpers or kfunc-style calls `bpf_copy_from_user`, `bpf_copy_from_user_str`, `bpf_map_lookup_elem`, `bpf_obj_drop`, `bpf_obj_new`, `bpf_printk`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_this_cpu_ptr`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above.

## Risks
Spin locks must be released on every path and cannot be used with disallowed helper calls or escaping pointers; some behavior is intentionally negative or regression-oriented; a successful load/run can indicate a broken test expectation.

## Test and Build Signals
build should emit executable BPF sections for 13 attach target(s); runtime signal is the expected negative or regression outcome asserted by the user-space selftest; the object declares a GPL license section for helpers that require GPL-compatible programs.
