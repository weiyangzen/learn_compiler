# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_storage.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `.maps, cgroup_skb/egress, .maps, .maps, cgroup/sock_create`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `.maps`, `cgroup_skb/egress`, `cgroup/sock_create`, `license`. Maps/data: `cgroup_storage` (BPF_MAP_TYPE_CGROUP_STORAGE, key struct bpf_cgroup_storage_key, value __u64); `cgroup_storage_oob` (BPF_MAP_TYPE_CGROUP_STORAGE, key struct bpf_cgroup_storage_key, value __u32); `lru_map` (BPF_MAP_TYPE_LRU_PERCPU_HASH, key __u32, value __u32). Functions/callbacks: `bpf_prog`, `trigger_oob`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `bpf_cgroup_storage_key`, `__sk_buff`, `bpf_sock`. Helper/kfunc calls observed: `bpf_get_local_storage`, `bpf_long_memcpy`, `bpf_map_update_elem`, `bpf_obj_memcpy`, `bpf_prog`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `linux/bpf.h`, `bpf/bpf_helpers.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `.maps`, `cgroup_skb/egress`, `cgroup/sock_create`, `license`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
