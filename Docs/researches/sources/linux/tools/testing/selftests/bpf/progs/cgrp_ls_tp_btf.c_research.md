# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_ls_tp_btf.c

## Purpose
Cgroup-related BPF selftest covering cgroup storage, cgroup IDs, or cgroup device access decisions. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map map_a (BPF_MAP_TYPE_CGRP_STORAGE)`
- `map map_b (BPF_MAP_TYPE_CGRP_STORAGE)`
- `program bpf_task_get_cgroup1 (license)`
- `program bpf_task_get_cgroup1 (.maps)`
- `program on_enter (tp_btf/sys_enter)`
- `program on_exit (tp_btf/sys_exit)`
- `global int mismatch_cnt = 0`
- `global int enter_cnt = 0`
- `global int exit_cnt = 0`
- `global int target_hid = 0`
- `global bool is_cgroup1 = 0`
- `kfunc/ksym bpf_cgroup_release`
- `kfunc/ksym bpf_task_get_cgroup1`
- `helper bpf_cgroup_release`
- `helper bpf_cgrp_storage_delete`
- `helper bpf_cgrp_storage_get`
- `helper bpf_get_current_task_btf`
- `helper bpf_task_get_cgroup1`
Type declarations visible in this file include `struct cgroup`.

## Control Flow
- `bpf_task_get_cgroup1` attaches at `license` and implements the section-specific assertion with direct C logic.
- `bpf_task_get_cgroup1` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `on_enter` attaches at `tp_btf/sys_enter` and filters or records the current test process; calls `bpf_cgroup_release`, `bpf_get_current_task_btf`, `bpf_task_get_cgroup1`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `on_exit` attaches at `tp_btf/sys_exit` and filters or records the current test process; calls `bpf_cgroup_release`, `bpf_get_current_task_btf`, `bpf_task_get_cgroup1`; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- BPF helper/kfunc calls used in the source include `bpf_cgroup_release`, `bpf_cgrp_storage_delete`, `bpf_cgrp_storage_get`, `bpf_get_current_task_btf`, `bpf_task_get_cgroup1`, `bpf_cgroup_release`, `bpf_task_get_cgroup1`.
- Local preprocessor symbols shape test cases: `MAGIC_VALUE`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `tp_btf/sys_enter`, `tp_btf/sys_exit`.
- Maps provide the user-space synchronization surface: `map_a (BPF_MAP_TYPE_CGRP_STORAGE)`, `map_b (BPF_MAP_TYPE_CGRP_STORAGE)`.
- Top-level globals such as `int mismatch_cnt`, `int enter_cnt`, `int exit_cnt`, `int target_hid`, `bool is_cgroup1` are intended for skeleton-side setup or result inspection when not declared constant test data.

## Risks
- Tracing attach points depend on BTF names and kernel configuration; optional sections marked with `?` may be skipped by the harness.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `"vmlinux.h"`, `<bpf/bpf_helpers.h>`, `<bpf/bpf_tracing.h>`.
- Important local macros/constants: `MAGIC_VALUE`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
