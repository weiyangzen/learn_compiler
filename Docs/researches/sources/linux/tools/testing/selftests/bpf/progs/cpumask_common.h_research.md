# Research: sources/linux/tools/testing/selftests/bpf/progs/cpumask_common.h

## Purpose
Header with shared cpumask kfunc declarations, result codes, and test scaffolding for cpumask selftests. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `kfunc/ksym bpf_cpumask_acquire`
- `kfunc/ksym bpf_cpumask_and`
- `kfunc/ksym bpf_cpumask_any_and_distribute`
- `kfunc/ksym bpf_cpumask_any_distribute`
- `kfunc/ksym bpf_cpumask_clear`
- `kfunc/ksym bpf_cpumask_clear_cpu`
- `kfunc/ksym bpf_cpumask_copy`
- `kfunc/ksym bpf_cpumask_create`
- `kfunc/ksym bpf_cpumask_empty`
- `kfunc/ksym bpf_cpumask_equal`
- `kfunc/ksym bpf_cpumask_first`
- `kfunc/ksym bpf_cpumask_first_and`
- `kfunc/ksym bpf_cpumask_first_zero`
- `kfunc/ksym bpf_cpumask_full`
- `kfunc/ksym bpf_cpumask_intersects`
- `kfunc/ksym bpf_cpumask_or`
- `kfunc/ksym bpf_cpumask_populate`
- `kfunc/ksym bpf_cpumask_release`
- `kfunc/ksym bpf_cpumask_set_cpu`
- `kfunc/ksym bpf_cpumask_setall`
- `kfunc/ksym bpf_cpumask_subset`
- `kfunc/ksym bpf_cpumask_test_and_clear_cpu`
- `kfunc/ksym bpf_cpumask_test_and_set_cpu`
- `kfunc/ksym bpf_cpumask_test_cpu`
- `kfunc/ksym bpf_cpumask_weight`
- `kfunc/ksym bpf_cpumask_xor`
- `kfunc/ksym bpf_rcu_read_lock`
- `kfunc/ksym bpf_rcu_read_unlock`
- `helper bpf_cpumask_acquire`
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
- `helper bpf_kptr_xchg`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_rcu_read_lock`
Type declarations visible in this file include `struct __cpumask_map_value`, `struct array_map`, `struct bpf_cpumask`, `struct bpf_cpumask`.

## Control Flow
- No loadable `SEC(...)` program is defined; this file contributes declarations, constants, or inline helpers consumed by other selftests.

## Dependencies
- Source-level dependencies are `"errno.h"`, `<stdbool.h>`.
- BPF helper/kfunc calls used in the source include `bpf_cpumask_acquire`, `bpf_cpumask_and`, `bpf_cpumask_any_and_distribute`, `bpf_cpumask_any_distribute`, `bpf_cpumask_clear`, `bpf_cpumask_clear_cpu`, `bpf_cpumask_copy`, `bpf_cpumask_create`, `bpf_cpumask_empty`, `bpf_cpumask_equal`, `bpf_cpumask_first`, `bpf_cpumask_first_and`, `bpf_cpumask_first_zero`, `bpf_cpumask_full`, `bpf_cpumask_intersects`, `bpf_cpumask_or`, `bpf_cpumask_populate`, `bpf_cpumask_release`, and 41 more.
- Local preprocessor symbols shape test cases: `_CPUMASK_COMMON_H`, `CPUMASK_KPTR_FIELDS_MAX`, `private`.

## Integration Points
- Included by neighboring BPF programs at compile time; it has no standalone attach point in this source.

## Risks
- Reference-counted kptr/cpumask paths must release acquired objects on every branch or the verifier rejects the program.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"errno.h"`, `<stdbool.h>`.
- Important local macros/constants: `_CPUMASK_COMMON_H`, `CPUMASK_KPTR_FIELDS_MAX`, `private`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
