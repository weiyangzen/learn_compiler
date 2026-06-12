# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_ls_sleepable.c

## Purpose
Cgroup-related BPF selftest covering cgroup storage, cgroup IDs, or cgroup device access decisions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map map_a (BPF_MAP_TYPE_CGRP_STORAGE)`
- `program bpf_task_get_cgroup1 (license)`
- `program bpf_task_get_cgroup1 (.maps)`
- `program cgroup_iter (?iter.s/cgroup)`
- `global __s32 target_pid`
- `global __u64 cgroup_id`
- `global int target_hid`
- `global bool is_cgroup1`
- `kfunc/ksym bpf_cgroup_release`
- `kfunc/ksym bpf_rcu_read_lock`
- `kfunc/ksym bpf_rcu_read_unlock`
- `kfunc/ksym bpf_task_get_cgroup1`
- `helper bpf_cgroup_release`
- `helper bpf_cgrp_storage_get`
- `helper bpf_get_current_task_btf`
- `helper bpf_rcu_read_lock`
- `helper bpf_rcu_read_unlock`
- `helper bpf_task_get_cgroup1`
Type declarations visible in this file include `struct cgroup`.

## Control Flow
- `bpf_task_get_cgroup1` attaches at `license` and implements the section-specific assertion with direct C logic.
- `bpf_task_get_cgroup1` attaches at `.maps` and reads or mutates context fields; calls `bpf_cgrp_storage_get`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `cgroup_iter` attaches at `?iter.s/cgroup` and reads or mutates context fields; calls `bpf_cgrp_storage_get`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- BPF helper/kfunc calls used in the source include `bpf_cgroup_release`, `bpf_cgrp_storage_get`, `bpf_get_current_task_btf`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_get_cgroup1`, `bpf_cgroup_release`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_task_get_cgroup1`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `?iter.s/cgroup`.
- Maps provide the user-space synchronization surface: `map_a (BPF_MAP_TYPE_CGRP_STORAGE)`.
- Top-level globals such as `__s32 target_pid`, `__u64 cgroup_id`, `int target_hid`, `bool is_cgroup1` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`, `"bpf_misc.h"`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- Some sections are optional (`?SEC` style), so harness behavior may tolerate missing attach support on older kernels.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
