# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_qdisc_fail__incompl_ops.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `license, struct_ops, struct_ops, struct_ops, struct_ops`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `license`, `struct_ops`, `.struct_ops`. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 4. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `sk_buff`, `Qdisc`, `bpf_sk_buff_ptr`, `Qdisc_ops`. Helper/kfunc calls observed: `bpf_qdisc_skb_drop`.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `vmlinux.h`, `bpf_experimental.h`, `bpf_qdisc_common.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; experimental kfunc/list/kptr helpers.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift; helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `struct_ops`, `.struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
