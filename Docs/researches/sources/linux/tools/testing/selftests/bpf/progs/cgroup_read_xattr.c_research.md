# Research: sources/linux/tools/testing/selftests/bpf/progs/cgroup_read_xattr.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, lsm.s/socket_connect, lsm/socket_connect, lsm/socket_connect, lsm.s/socket_connect`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `lsm.s/socket_connect`, `lsm/socket_connect`, `cgroup/sendmsg4`. Maps/data: no BPF map definition in this file. Functions/callbacks: `read_xattr`, `__msg`; BPF_PROG-style wrappers: 7. Globals and knobs: `_license`, `value`. Kernel/user visible structs or local type references: `cgroup`, `bpf_dynptr`, `cgroup_subsys_state`. Helper/kfunc calls observed: `bpf_cgroup_ancestor`, `bpf_cgroup_from_id`, `bpf_cgroup_read_xattr`, `bpf_cgroup_release`, `bpf_dynptr_from_mem`, `bpf_for_each`, `bpf_get_current_cgroup_id`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_experimental.h`, `bpf_misc.h`. Defined macros: none declared in this file. Test-loader annotations: `__success`, `__failure`, `__msg`. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations; experimental kfunc/list/kptr helpers.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift; helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `lsm.s/socket_connect`, `lsm/socket_connect`; generic test_loader reads decl-tag annotations `__success`, `__failure`, `__msg`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
