# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_skb_direct_packet_access.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `cgroup_skb/ingress, license`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `cgroup_skb/ingress`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `direct_packet_access`; BPF_PROG-style wrappers: 0. Globals and knobs: `data_end`, `_license`. Kernel/user visible structs or local type references: `__sk_buff`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `cgroup_skb/ingress`, `license`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
