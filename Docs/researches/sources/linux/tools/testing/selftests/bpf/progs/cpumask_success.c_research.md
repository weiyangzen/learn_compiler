# Research: sources/linux/tools/testing/selftests/bpf/progs/cpumask_success.c

## Purpose
BPF cpumask kfunc selftest covering allocation, mutation, release, and verifier acceptance or rejection. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `program test_alloc_free_cpumask (tp_btf/task_newtask)`
- `program test_set_clear_cpu (tp_btf/task_newtask)`
- `program test_setall_clear_cpu (tp_btf/task_newtask)`
- `program test_first_firstzero_cpu (tp_btf/task_newtask)`
- `program test_firstand_nocpu (tp_btf/task_newtask)`
- `program test_test_and_set_clear (tp_btf/task_newtask)`
- `program test_and_or_xor (tp_btf/task_newtask)`
- `program test_intersects_subset (tp_btf/task_newtask)`
- `program test_copy_any_anyand (tp_btf/task_newtask)`
- `program test_insert_leave (tp_btf/task_newtask)`
- `program test_insert_remove_release (tp_btf/task_newtask)`
- `program test_global_mask_rcu (tp_btf/task_newtask)`
- `program test_global_mask_array_one_rcu (tp_btf/task_newtask)`
- `program test_global_mask_array_rcu (tp_btf/task_newtask)`
- `program test_global_mask_array_l2_rcu (tp_btf/task_newtask)`
- `program test_global_mask_nested_rcu (tp_btf/task_newtask)`
- `program test_global_mask_nested_deep_rcu (tp_btf/task_newtask)`
- `program test_global_mask_nested_deep_array_rcu (tp_btf/task_newtask)`
- `program test_cpumask_weight (tp_btf/task_newtask)`
- `program test_refcount_null_tracking (tp_btf/task_newtask)`
- `program test_populate_reject_small_mask (tp_btf/task_newtask)`
- `program test_populate_reject_unaligned (tp_btf/task_newtask)`
- `program test_populate (tp_btf/task_newtask)`
- `global int pid, nr_cpus`
- `global extern bool CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS __kconfig __weak`
- `helper bpf_cpumask_and`
- `helper bpf_cpumask_any_and_distribute`
- `helper bpf_cpumask_any_distribute`
- `helper bpf_cpumask_clear`
- `helper bpf_cpumask_clear_cpu`
- `helper bpf_cpumask_copy`
- `helper bpf_cpumask_create`
- `helper bpf_cpumask_empty`
- `helper bpf_cpumask_equal`
- `helper bpf_cpumask_first`
- `helper bpf_cpumask_first_and`
- `helper bpf_cpumask_first_zero`
- `helper bpf_cpumask_full`
- `helper bpf_cpumask_intersects`
- `helper bpf_cpumask_or`
- `helper bpf_cpumask_populate`
- `helper bpf_cpumask_release`
- `helper bpf_cpumask_set_cpu`
- `helper bpf_cpumask_setall`
- `helper bpf_cpumask_subset`
- `helper bpf_cpumask_test_and_clear_cpu`
- `helper bpf_cpumask_test_and_set_cpu`
- `helper bpf_cpumask_test_cpu`
- `helper bpf_cpumask_weight`
- `helper bpf_cpumask_xor`
- `helper bpf_for`
- `helper bpf_get_current_pid_tgid`
- `helper bpf_kptr_xchg`
- `helper bpf_printk`
- `helper bpf_rcu_read_lock`
Type declarations visible in this file include `struct kptr_nested`, `struct kptr_nested_pair`, `struct kptr_nested_mid`, `struct kptr_nested_deep`, `struct kptr_nested_deep_array_1_2`, `struct kptr_nested_deep_array_1_1`, `struct kptr_nested_deep_array_1`, `struct kptr_nested_deep_array_2_2`, `struct kptr_nested_deep_array_2_1`, `struct kptr_nested_deep_array_2`, `struct kptr_nested_deep_array_3_2`, `struct kptr_nested_deep_array_3_1`, and 1 more.

## Control Flow
- `test_alloc_free_cpumask` attaches at `tp_btf/task_newtask` and calls `bpf_cpumask_release`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_set_clear_cpu` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_clear_cpu`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`, `bpf_cpumask_test_cpu`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_setall_clear_cpu` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_clear`, `bpf_cpumask_empty`, `bpf_cpumask_full`, `bpf_cpumask_release`, `bpf_cpumask_setall`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_first_firstzero_cpu` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_first`, `bpf_cpumask_first_zero`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`, `bpf_printk`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_firstand_nocpu` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_first_and`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_test_and_set_clear` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_release`, `bpf_cpumask_test_and_clear_cpu`, `bpf_cpumask_test_and_set_cpu`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_and_or_xor` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_and`, `bpf_cpumask_empty`, `bpf_cpumask_equal`, `bpf_cpumask_or`, `bpf_cpumask_release`, and 3 more; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_intersects_subset` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_intersects`, `bpf_cpumask_or`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`, `bpf_cpumask_subset`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_copy_any_anyand` attaches at `tp_btf/task_newtask` and records status in global `err`; calls `bpf_cpumask_any_and_distribute`, `bpf_cpumask_any_distribute`, `bpf_cpumask_copy`, `bpf_cpumask_equal`, `bpf_cpumask_or`, and 2 more; has zero-return paths used for filtering, denial, or success depending on attach type.
- `test_insert_leave` attaches at `tp_btf/task_newtask` and records status in global `err`; has zero-return paths used for filtering, denial, or success depending on attach type.
- The remaining 13 section programs follow the same selftest pattern and broaden coverage across related attach points or failure modes.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"cpumask_common.h"`.
- BPF helper/kfunc calls used in the source include `bpf_cpumask_and`, `bpf_cpumask_any_and_distribute`, `bpf_cpumask_any_distribute`, `bpf_cpumask_clear`, `bpf_cpumask_clear_cpu`, `bpf_cpumask_copy`, `bpf_cpumask_create`, `bpf_cpumask_empty`, `bpf_cpumask_equal`, `bpf_cpumask_first`, `bpf_cpumask_first_and`, `bpf_cpumask_first_zero`, `bpf_cpumask_full`, `bpf_cpumask_intersects`, `bpf_cpumask_or`, `bpf_cpumask_populate`, `bpf_cpumask_release`, `bpf_cpumask_set_cpu`, and 13 more.
- Local preprocessor symbols shape test cases: `CPUMASK_TEST_MASKLEN`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, `tp_btf/task_newtask`, and 13 more.
- Top-level globals such as `int pid, nr_cpus`, `extern bool CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS __kconfig __weak` are intended for skeleton-side setup or result inspection when not declared constant test data.
- The filename marks expected verifier/load outcome and is part of the selftest contract.

## Risks
- Reference-counted kptr/cpumask paths must release acquired objects on every branch or the verifier rejects the program.
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_tracing.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"cpumask_common.h"`.
- Important local macros/constants: `CPUMASK_TEST_MASKLEN`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
