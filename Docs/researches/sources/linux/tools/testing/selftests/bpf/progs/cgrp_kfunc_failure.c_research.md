# Research: sources/linux/tools/testing/selftests/bpf/progs/cgrp_kfunc_failure.c

## Purpose
Exercises cgroup-oriented BPF behavior through sections `license, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir, tp_btf/cgroup_mkdir, kretprobe/cgroup_destroy_locked`. The file participates in selftests for cgroup storage, cgroup hooks, iterator state, local storage, packet lookup, or cgroup kfunc lifetime rules.

## Important APIs/Data Structures
Sections: `license`, `tp_btf/cgroup_mkdir`, `kretprobe/cgroup_destroy_locked`. Maps/data: no BPF map definition in this file. Functions/callbacks: `TRACE_EVENT`, `__msg`; BPF_PROG-style wrappers: 13. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `cgroup`, `__cgrps_kfunc_map_value`. Helper/kfunc calls observed: `bpf_cgroup_acquire`, `bpf_cgroup_release`, `bpf_kptr_xchg`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read_kernel`, `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`.

## Control Flow
Attached cgroup hooks run when the tested socket, packet, task, or cgroup event occurs. The callback reads context state, updates globals/maps/local storage, and returns a hook-specific allow, deny, or status value for the harness to inspect.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `cgrp_kfunc_common.h`. Defined macros: none declared in this file. Test-loader annotations: `__failure`, `__msg`. Build depends on kernel BTF/vmlinux type availability; test_loader BTF decl-tag annotations.

## Integration Points
Attached to test cgroups, cgroup iterators, LSM hooks, tracepoints, or cgroup local-storage maps depending on the section. The user-space side triggers matching kernel events and reads globals/maps for assertions.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift; helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints; reference/lifetime rules are strict and verifier regressions often appear as load-time failures

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `tp_btf/cgroup_mkdir`, `kretprobe/cgroup_destroy_locked`; generic test_loader reads decl-tag annotations `__failure`, `__msg`; socket/cgroup harness should observe expected return values, rewrites, counters, or local-storage changes.
