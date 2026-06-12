# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_kfunc_common.h

## Purpose
Exercises cgroup-oriented BPF behavior through sections `.maps`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `.maps`. Maps/data: `__cgrps_kfunc_map` (BPF_MAP_TYPE_HASH, key int, value struct __cgrps_kfunc_map_value). Functions/callbacks: `cgrps_kfunc_map_value_lookup`, `cgrps_kfunc_map_insert`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `__cgrps_kfunc_map_value`, `cgroup`. Helper/kfunc calls observed: `bpf_cgroup_acquire`, `bpf_cgroup_ancestor`, `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_kptr_xchg`, `bpf_map_delete_elem`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read_kernel`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `errno.h`, `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: `_CGRP_KFUNC_COMMON_H`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `.maps`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
