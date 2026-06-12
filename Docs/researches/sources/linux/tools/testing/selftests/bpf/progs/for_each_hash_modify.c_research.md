# Research: sources/linux/tools/testing/selftests/bpf/progs/for_each_hash_modify.c

## Purpose
Map-iteration selftest for bpf_for_each_map_elem callback behavior and verifier constraints. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map hashmap (BPF_MAP_TYPE_HASH)`
- `program cb (license)`
- `program cb (.maps)`
- `program test_pkt_access (tc)`
- `helper bpf_for_each_map_elem`
- `helper bpf_map_delete_elem`
- `helper bpf_map_update_elem`

## Control Flow
- `cb` attaches at `license` and implements the section-specific assertion with direct C logic.
- `cb` attaches at `.maps` and calls `bpf_map_delete_elem`, `bpf_map_update_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_pkt_access` attaches at `tc` and calls `bpf_for_each_map_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_for_each_map_elem`, `bpf_map_delete_elem`, `bpf_map_update_elem`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `tc`.
- Maps provide the user-space synchronization surface: `hashmap (BPF_MAP_TYPE_HASH)`.

## Risks
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
