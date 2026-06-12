# Research: sources/linux/tools/testing/selftests/bpf/progs/test_bpf_ma.c

## Purpose

This allocator selftest exercises BPF memory allocator object creation and destruction, including normal and percpu allocations stored through map kptr fields.

## Important APIs/Data Structures

- Functions/program labels: `batch_alloc`, `batch_free`, `batch_percpu_alloc`, `batch_percpu_free`, `test_batch_alloc_free`, `test_free_through_map_free`, `test_batch_percpu_alloc_free`, `test_percpu_free_through_map_free`.
- BPF helpers/kfunc calls: `bpf_map_lookup_elem`, `bpf_obj_new_impl`, `bpf_kptr_xchg`, `bpf_obj_drop`, `bpf_percpu_obj_new_impl`, `bpf_percpu_obj_drop`, `bpf_get_current_pid_tgid`.
- Important structs/types referenced or declared include `generic_map_value`, `bpf_map`.
- Compile-time configuration/macros visible in the file include `DEFINE_ARRAY_WITH_KPTR`, `DEFINE_ARRAY_WITH_PERCPU_KPTR`, `CALL_BATCH_ALLOC`, `CALL_BATCH_ALLOC_FREE`, `CALL_BATCH_PERCPU_ALLOC`, `CALL_BATCH_PERCPU_ALLOC_FREE`.
- Global state used as selftest signals includes `data_sizes`, `data_btf_ids`, `percpu_data_sizes`, `percpu_data_btf_ids`.

## Control Flow

- Batch allocation helpers allocate objects, store pointers in map values, and corresponding free helpers drop normal or percpu allocated objects so allocator reference accounting can be verified.

## Dependencies

- Direct includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_experimental.h`, `bpf_misc.h`.
- Runtime helper/kfunc dependencies: `bpf_map_lookup_elem`, `bpf_obj_new_impl`, `bpf_kptr_xchg`, `bpf_obj_drop`, `bpf_percpu_obj_new_impl`, `bpf_percpu_obj_drop`, `bpf_get_current_pid_tgid`.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `.maps`.

## Risks

- The main risk is changing small verifier-focused patterns whose exact acceptance or rejection is the purpose of the selftest.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
