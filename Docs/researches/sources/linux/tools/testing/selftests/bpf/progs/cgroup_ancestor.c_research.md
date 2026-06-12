# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_ancestor.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `tc, license`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `tc`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `log_nth_level`, `log_cgroup_id`; BPF_PROG-style wrappers: 0. Globals and knobs: `cgroup_ids`, `dport`, `_license`. Kernel/user visible structs or local type references: `__sk_buff`, `sock`. Helper/kfunc calls observed: `bpf_core_cast`, `bpf_skb_ancestor_cgroup_id`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_tracing_net.h`. Defined macros: `NUM_CGROUP_LEVELS`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `tc`, `license`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
