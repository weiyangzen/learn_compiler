# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_hierarchical_stats.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, .maps, .maps, tp_btf/cgroup_attach_task, fentry/bpf_rstat_flush`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `tp_btf/cgroup_attach_task`, `fentry/bpf_rstat_flush`, `iter.s/cgroup`. Maps/data: `percpu_attach_counters` (BPF_MAP_TYPE_PERCPU_HASH, key __u64, value struct percpu_attach_counter); `attach_counters` (BPF_MAP_TYPE_HASH, key __u64, value struct attach_counter). Functions/callbacks: `cgroup_id`, `create_percpu_attach_counter`, `create_attach_counter`; BPF_PROG-style wrappers: 3. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `percpu_attach_counter`, `attach_counter`, `cgroup_subsys_state`, `cgroup`, `task_struct`, `bpf_iter_meta`, `seq_file`. Helper/kfunc calls observed: `bpf_get_smp_processor_id`, `bpf_map_lookup_elem`, `bpf_map_lookup_percpu_elem`, `bpf_map_update_elem`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf/bpf_core_read.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `tp_btf/cgroup_attach_task`, `fentry/bpf_rstat_flush`, `iter.s/cgroup`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
