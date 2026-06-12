# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_cc_cubic.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `struct_ops, struct_ops, struct_ops, struct_ops, struct_ops`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `struct_ops`, `.struct_ops`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `div64_u64`, `tcp_update_pacing_rate`, `tcp_cwnd_reduction`, `tcp_may_raise_cwnd`; BPF_PROG-style wrappers: 7. Globals and knobs: `_license`. Kernel/user visible structs or local type references: `tcp_congestion_ops`, `sock`, `ack_sample`, `tcp_sock`, `rate_sample`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: `USEC_PER_SEC`, `TCP_PACING_SS_RATIO`, `TCP_PACING_CA_RATIO`, `TCP_REORDERING`. Test-loader annotations: none declared in this file. Build depends on test-local network constant/type aliases.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
