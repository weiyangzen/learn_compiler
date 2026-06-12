# Research: sources/linux/tools/testing/selftests/bpf/progs/inner_array_lookup.c

## Purpose
Map selftest focused on hash/array map lookup, update, reuse, or map-in-map behavior. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program SEC (.maps)`
- `program handle__sys_enter (raw_tp/sys_enter)`
- `helper bpf_map_lookup_elem`
Type declarations visible in this file include `struct inner_map`, `struct outer_map`.

## Control Flow
- `SEC` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `handle__sys_enter` attaches at `raw_tp/sys_enter` and calls `bpf_map_lookup_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_map_lookup_elem`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `.maps`, `raw_tp/sys_enter`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
