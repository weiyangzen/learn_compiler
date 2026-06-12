# Research: sources/linux/tools/testing/selftests/bpf/progs/cg_storage_multi_isolated.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `.maps, cgroup_skb/egress, cgroup_skb/egress, cgroup_skb/ingress`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `.maps`, `cgroup_skb/egress`, `cgroup_skb/ingress`. Maps/data: `cgroup_storage` (BPF_MAP_TYPE_CGROUP_STORAGE, key struct bpf_cgroup_storage_key, value struct cgroup_value). Functions/callbacks: `egress1`, `egress2`, `ingress`; BPF_PROG-style wrappers: 0. Globals and knobs: `invocations`. Kernel/user visible structs or local type references: `bpf_cgroup_storage_key`, `cgroup_value`, `__sk_buff`. Helper/kfunc calls observed: `bpf_get_local_storage`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `errno.h`, `linux/bpf.h`, `linux/ip.h`, `linux/udp.h`, `bpf/bpf_helpers.h`, `progs/cg_storage_multi.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `.maps`, `cgroup_skb/egress`, `cgroup_skb/ingress`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
