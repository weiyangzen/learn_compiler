# Research: sources/linux/tools/testing/selftests/bpf/progs/for_each_hash_map_elem.c

## Purpose
Map-iteration selftest for bpf_for_each_map_elem callback behavior and verifier constraints. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map hashmap (BPF_MAP_TYPE_HASH)`
- `map percpu_map (BPF_MAP_TYPE_PERCPU_HASH)`
- `program check_hash_elem (license)`
- `program check_hash_elem (.maps)`
- `program test_pkt_access (tc)`
- `global __u32 percpu_called = 0`
- `global __u32 percpu_key = 0`
- `global __u64 percpu_val = 0`
- `global int percpu_output = 0`
- `global int hashmap_elems = 0`
- `global int percpu_map_elems = 0`
- `helper bpf_for_each_map_elem`
- `helper bpf_get_smp_processor_id`
- `helper bpf_map_delete_elem`
Type declarations visible in this file include `struct callback_ctx`.

## Control Flow
- `check_hash_elem` attaches at `license` and implements the section-specific assertion with direct C logic.
- `check_hash_elem` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `test_pkt_access` attaches at `tc` and calls `bpf_for_each_map_elem`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_for_each_map_elem`, `bpf_get_smp_processor_id`, `bpf_map_delete_elem`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `tc`.
- Maps provide the user-space synchronization surface: `hashmap (BPF_MAP_TYPE_HASH)`, `percpu_map (BPF_MAP_TYPE_PERCPU_HASH)`.
- Top-level globals such as `__u32 percpu_called`, `__u32 percpu_key`, `__u64 percpu_val`, `int percpu_output`, `int hashmap_elems`, `int percpu_map_elems` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Callback-based control flow must preserve verifier-provable pointer lifetimes and scalar bounds across iterations.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
