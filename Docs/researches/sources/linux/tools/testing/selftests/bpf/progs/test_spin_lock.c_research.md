# Research: sources/linux/tools/testing/selftests/bpf/progs/test_spin_lock.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_spin_lock.c` exercises valid BPF spin lock use in maps, cgroup storage, data sections, and subprogram call paths. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `bpf_spin_lock_test` (`cgroup_skb/ingress`), `lock_static_subprog_call` (`tc`), `lock_static_subprog_lock` (`tc`), `lock_static_subprog_unlock` (`tc`).
- maps `hmap` (BPF_MAP_TYPE_HASH), `cls_map` (BPF_MAP_TYPE_CGROUP_STORAGE), `vqueue` (BPF_MAP_TYPE_ARRAY).
- types `hmap_elem`, `bpf_spin_lock`, `cls_elem`, `bpf_cgroup_storage_key`, `bpf_vqueue`.
- helpers/subprograms `static_subprog`, `static_subprog_lock`, `static_subprog_unlock`.
- globals `_license`.
- macros/constants `CREDIT_PER_NS`.

## Control Flow
The executable BPF entry points are `bpf_spin_lock_test` in `cgroup_skb/ingress`, `lock_static_subprog_call` in `tc`, `lock_static_subprog_lock` in `tc`, `lock_static_subprog_unlock` in `tc`. Control is organized around lookup or local-storage acquisition, entering a spin-locked critical section, mutating protected fields, and releasing the lock before return. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `linux/bpf.h`, `linux/version.h`, `bpf/bpf_helpers.h`; local selftest headers `bpf_misc.h`; BPF helpers or kfunc-style calls `bpf_get_local_storage`, `bpf_ktime_get_ns`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_spin_lock`, `bpf_spin_lock_test`, `bpf_spin_unlock`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions.

## Risks
Spin locks must be released on every path and cannot be used with disallowed helper calls or escaping pointers.

## Test and Build Signals
build should emit executable BPF sections for 4 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
