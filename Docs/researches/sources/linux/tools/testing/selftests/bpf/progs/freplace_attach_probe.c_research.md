# Research: sources/linux/tools/testing/selftests/bpf/progs/freplace_attach_probe.c

## Purpose
BPF-to-BPF function replacement selftest that validates attach targets, replacement signatures, and verifier/link behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map hash_map (BPF_MAP_TYPE_HASH)`
- `program SEC (.maps)`
- `program new_handle_kprobe (freplace/handle_kprobe)`
- `helper bpf_map_lookup_elem`
- `helper bpf_spin_lock`
- `helper bpf_spin_unlock`
Type declarations visible in this file include `struct hmap_elem`.

## Control Flow
- `SEC` attaches at `.maps` and calls `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `new_handle_kprobe` attaches at `freplace/handle_kprobe` and calls `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/ptrace.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_map_lookup_elem`, `bpf_spin_lock`, `bpf_spin_unlock`.
- Local preprocessor symbols shape test cases: `VAR_NUM`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `freplace/handle_kprobe`.
- Maps provide the user-space synchronization surface: `hash_map (BPF_MAP_TYPE_HASH)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/ptrace.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Important local macros/constants: `VAR_NUM`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
