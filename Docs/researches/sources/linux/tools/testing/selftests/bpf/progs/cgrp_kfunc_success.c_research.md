# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_kfunc_success.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `tp_btf/cgroup_mkdir`, `syscall`. Maps/data: no BPF map definition in this file. Functions/callbacks: `TRACE_EVENT`, `test_cgrp_from_id_ns`; BPF_PROG-style wrappers: 6. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `cgroup`, `__cgrps_kfunc_map_value`. Helper/kfunc calls observed: `bpf_cgroup_acquire`, `bpf_cgroup_ancestor`, `bpf_cgroup_from_id`, `bpf_cgroup_release`, `bpf_get_current_pid_tgid`, `bpf_kptr_xchg`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `cgrp_kfunc_common.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `tp_btf/cgroup_mkdir`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
