# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_dctcp.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `license, .maps, struct_ops, struct_ops, struct_ops`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `struct_ops`, `.struct_ops`. Maps/data: `sk_stg_map` (BPF_MAP_TYPE_SK_STORAGE, key int, value int). Functions/callbacks: `dctcp_reset`, `dctcp_react_to_loss`, `dctcp_ece_ack_cwr`, `dctcp_ece_ack_update`; BPF_PROG-style wrappers: 7. Globals and knobs: `_license`, `bpf_dctcp`, `tcp_cdg`, `cc_res`, `tcp_cdg_res`, `stg_result`, `ebusy_cnt`. Kernel/user visible structs or local type references: `bpf_dctcp`, `tcp_sock`, `sock`, `tcp_congestion_ops`. Helper/kfunc calls observed: `bpf_dctcp_init`, `bpf_getsockopt`, `bpf_setsockopt`, `bpf_sk_storage_delete`, `bpf_sk_storage_get`, `bpf_tcp_send_ack`.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`. Defined macros: `EBUSY`, `min_not_zero`, `DCTCP_MAX_ALPHA`. Test-loader annotations: none declared in this file. Build depends on test-local network constant/type aliases.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
