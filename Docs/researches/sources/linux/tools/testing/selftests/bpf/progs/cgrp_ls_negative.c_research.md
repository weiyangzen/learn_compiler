# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_ls_negative.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, .maps, tp_btf/sys_enter`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `tp_btf/sys_enter`. Maps/data: `map_a` (BPF_MAP_TYPE_CGRP_STORAGE, key int, value long). Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 1. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `pt_regs`, `task_struct`, `cgroup`. Helper/kfunc calls observed: `bpf_cgrp_storage_get`, `bpf_get_current_task_btf`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift; helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `tp_btf/sys_enter`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
