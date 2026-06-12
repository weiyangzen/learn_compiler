# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_smc.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `license, fentry/smc_release, fentry/smc_switch_to_fallback, .maps, fmod_ret/update_socket_protocol`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `license`, `fentry/smc_release`, `fentry/smc_switch_to_fallback`, `.maps`, `fmod_ret/update_socket_protocol`, `struct_ops`, `.struct_ops`. Maps/data: `smc_policy_ip` (BPF_MAP_TYPE_HASH, key sizeof(struct smc_policy_ip_key, value sizeof(struct smc_policy_ip_value). Functions/callbacks: `smc_check`; BPF_PROG-style wrappers: 5. Globals and knobs: `_license`, `smc_cnt`, `fallback_cnt`, `default_ip_strat_value`. Kernel/user visible structs or local type references: `smc_sock___local`, `sock`, `smc_sock`, `smc_hs_ctrl___local`, `tcp_sock`, `inet_request_sock`, `netns_smc___local`, `net___local`, `socket`, `smc_policy_ip_key`, `smc_policy_ip_value`, `task_struct`. Helper/kfunc calls observed: `bpf_core_field_exists`, `bpf_get_current_task_btf`, `bpf_map_lookup_elem`.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_tracing_net.h`. Defined macros: `SMC_HS_CTRL_NAME_MAX`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `fentry/smc_release`, `fentry/smc_switch_to_fallback`, `.maps`, `fmod_ret/update_socket_protocol`, `struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
