# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_cubic.c

## Purpose
Defines BPF `struct_ops` programs for kernel extensibility testing, primarily TCP congestion-control or qdisc operations depending on the registered section set `license, struct_ops, struct_ops, struct_ops, struct_ops`. The object validates that BPF callbacks can replace kernel operation tables and interact with helper/kfunc APIs.

## Important APIs/Data Structures
Sections: `license`, `struct_ops`, `.struct_ops`. Maps/data: no BPF map definition in this file. Functions/callbacks: `bictcp_reset`, `div64_u64`, `fls64`, `bictcp_clock_us`, `bictcp_hystart_reset`, `cubic_root`, `bictcp_update`, `hystart_ack_delay`, `hystart_update`; BPF_PROG-style wrappers: 7. Globals and knobs: `_license`, `nodelay_init_reject`, `nodelay_cwnd_event_tx_start_reject`, `bpf_cubic_acked_called`. Kernel/user visible structs or local type references: `tcp_sock`, `bpf_bictcp`, `sock`, `ack_sample`, `tcp_congestion_ops`. Helper/kfunc calls observed: `bpf_setsockopt`.

## Control Flow
Kernel operation dispatch enters the exported `struct_ops` callbacks. The callbacks update per-connection or per-qdisc state, call allowed helpers/kfuncs, and return kernel-style status values that the user-space selftest compares with expected behavior.

## Dependencies
Includes: `bpf_tracing_net.h`, `bpf/bpf_tracing.h`, `errno.h`. Defined macros: `clamp`, `BICTCP_BETA_SCALE`, `BICTCP_HZ`, `HYSTART_ACK_TRAIN`, `HYSTART_DELAY`, `HYSTART_MIN_SAMPLES`, `HYSTART_DELAY_MIN`, `HYSTART_DELAY_MAX`, `HYSTART_DELAY_THRESH`, `HZ`, `USEC_PER_MSEC`, `USEC_PER_SEC`; plus 4 more. Test-loader annotations: none declared in this file. Build depends on test-local network constant/type aliases.

## Integration Points
Registered through libbpf `struct_ops` support so the kernel calls BPF callbacks via an operation table. User-space tests compare registration success, callback counters, and behavior of sockets or qdiscs using the BPF implementation.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `struct_ops`; struct_ops registration and callback execution are the primary build/runtime signals.
