# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_iter_memcg.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, .data.query, iter.s/cgroup`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `.data.query`, `iter.s/cgroup`. Maps/data: no BPF map definition in this file. Functions/callbacks: `cgroup_memcg_query`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `memcg_query`, `bpf_iter__cgroup`, `cgroup`, `cgroup_subsys_state`, `mem_cgroup`. Helper/kfunc calls observed: `bpf_core_enum_value`, `bpf_get_mem_cgroup`, `bpf_mem_cgroup_flush_stats`, `bpf_mem_cgroup_page_state`, `bpf_mem_cgroup_vm_events`, `bpf_put_mem_cgroup`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_core_read.h`, `cgroup_iter_memcg.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.data.query`, `iter.s/cgroup`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
