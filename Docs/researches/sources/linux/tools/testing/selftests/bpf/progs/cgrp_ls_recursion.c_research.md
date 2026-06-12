# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_ls_recursion.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, .maps, .maps, fentry/bpf_local_storage_update, tp_btf/sys_enter`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `fentry/bpf_local_storage_update`, `tp_btf/sys_enter`. Maps/data: `map_a` (BPF_MAP_TYPE_CGRP_STORAGE, key int, value long); `map_b` (BPF_MAP_TYPE_CGRP_STORAGE, key int, value long). Functions/callbacks: `__on_update`, `__on_enter`; BPF_PROG-style wrappers: 2. Globals and knobs: `_license`, `target_hid`, `is_cgroup1`. Kernel/user visible structs or local type references: `cgroup`, `task_struct`, `pt_regs`. Helper/kfunc calls observed: `bpf_cgroup_release`, `bpf_cgrp_storage_get`, `bpf_get_current_task_btf`, `bpf_task_get_cgroup1`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `fentry/bpf_local_storage_update`, `tp_btf/sys_enter`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
