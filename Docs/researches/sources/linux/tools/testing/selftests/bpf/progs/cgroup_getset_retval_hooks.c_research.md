# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_getset_retval_hooks.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `shared helper/header`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `ctx`. Helper/kfunc calls observed: `bpf_get_retval`, `bpf_set_retval`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `cgroup_getset_retval_hooks.h`. Defined macros: `BPF_RETVAL_HOOK`. Test-loader annotations: none declared in this file. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
