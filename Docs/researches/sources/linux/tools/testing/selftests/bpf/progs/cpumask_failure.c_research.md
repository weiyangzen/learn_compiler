# Research: sources/linux/tools/testing/selftests/bpf/progs/cpumask_failure.c

## Purpose
BPF cpumask kfunc selftest covering allocation, mutation, release, and verifier acceptance or rejection. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_alloc_no_release (license)`
- `program test_alloc_no_release (tp_btf/task_newtask)`
- `program test_alloc_double_release (tp_btf/task_newtask)`
- `program test_acquire_wrong_cpumask (tp_btf/task_newtask)`
- `program test_mutate_cpumask (tp_btf/task_newtask)`
- `program test_insert_remove_no_release (tp_btf/task_newtask)`
- `program test_cpumask_null (tp_btf/task_newtask)`
- `program test_global_mask_out_of_rcu (tp_btf/task_newtask)`
- `program test_global_mask_no_null_check (tp_btf/task_newtask)`
- `program test_global_mask_rcu_no_null_check (tp_btf/task_newtask)`
- `program test_invalid_nested_array (tp_btf/task_newtask)`
- `program test_populate_invalid_destination (tp_btf/task_newtask)`
- `program test_populate_invalid_source (tp_btf/task_newtask)`
- `helper bpf_cpumask_acquire`
- `helper bpf_cpumask_create`
- `helper bpf_cpumask_empty`
- `helper bpf_cpumask_populate`
- `helper bpf_cpumask_release`
- `helper bpf_cpumask_set_cpu`
- `helper bpf_cpumask_test_cpu`
- `helper bpf_kptr_xchg`
- `helper bpf_rcu_read_lock`
- `helper bpf_rcu_read_unlock`
Type declarations visible in this file include `struct kptr_nested_array_2`, `struct kptr_nested_array_1`, `struct kptr_nested_array`.

## Control Flow
- `test_alloc_no_release` attaches at `license` and implements the section-specific assertion with direct C logic.
- `test_alloc_no_release` attaches at `tp_btf/task_newtask` and has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_alloc_double_release` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_release`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_acquire_wrong_cpumask` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_acquire`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_mutate_cpumask` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_set_cpu`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_insert_remove_no_release` attaches at `tp_btf/task_newtask` and calls `bpf_kptr_xchg`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_cpumask_null` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_empty`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_global_mask_out_of_rcu` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_release`, `bpf_cpumask_test_cpu`, `bpf_kptr_xchg`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_global_mask_no_null_check` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_release`, `bpf_cpumask_test_cpu`, `bpf_kptr_xchg`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_global_mask_rcu_no_null_check` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_create`, `bpf_cpumask_release`, `bpf_kptr_xchg`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`; has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 3 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"cpumask_common.h"`.
- BPF helper/kfunc calls used in the source include `bpf_cpumask_acquire`, `bpf_cpumask_create`, `bpf_cpumask_empty`, `bpf_cpumask_populate`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`, `bpf_cpumask_test_cpu`, `bpf_kptr_xchg`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, and 3 more.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- This file is intentionally negative or edge-case oriented; a successful selftest may require verifier rejection for selected programs.
- Reference-counted kptr/cpumask paths must release acquired objects on every branch or the verifier rejects the program.
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"cpumask_common.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Contains inline verifier annotations or assertions whose messages/outcomes are consumed by the runtime selftests.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
