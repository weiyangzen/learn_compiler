# Research: sources/linux/tools/testing/selftests/bpf/progs/net_timestamping.c

## Purpose

`net_timestamping.c` is a TCP transmit timestamping sockops coverage file in the BPF selftests. It builds BPF bytecode for `fentry/tcp_sendmsg_locked`, `sockops` and uses `BPF_MAP_TYPE_SK_STORAGE`, `BPF_MAP_TYPE_HASH` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `fentry/tcp_sendmsg_locked`, `sockops`.
- Maps/data stores: `BPF_MAP_TYPE_SK_STORAGE`, `BPF_MAP_TYPE_HASH`.
- Callable/program entry points: `bpf_test_sockopt`, `bpf_test_access_sockopt`, `bpf_test_access_load_hdr_opt`, `bpf_test_access_cb_flags_set`, `bpf_test_access_bpf_calls`, `bpf_test_delay`, `BPF_PROG`, `skops_sockopt`, `trace_tcp_sendmsg_locked`.
- Local types: `sk_stg`, `sk_tskey`, `delay_info`.
- Observable globals: `monitored_pid`, `nr_active`, `nr_snd`, `nr_passive`, `nr_sched`, `nr_txsw`, `nr_ack`.

## Control Flow

At runtime the loader attaches the program sections (`fentry/tcp_sendmsg_locked`, `sockops`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_sock_ops_enable_tx_tstamp`, `bpf_test_sockopt`, `bpf_setsockopt`, `bpf_getsockopt`, `bpf_test_access_sockopt`, `bpf_test_access_load_hdr_opt`, `bpf_load_hdr_opt`, `bpf_test_access_cb_flags_set`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`, `bpf_kfuncs.h`, `errno.h`.
- BPF helpers/kfunc-style calls: `bpf_sock_ops_enable_tx_tstamp`, `bpf_test_sockopt`, `bpf_setsockopt`, `bpf_getsockopt`, `bpf_test_access_sockopt`, `bpf_test_access_load_hdr_opt`, `bpf_load_hdr_opt`, `bpf_test_access_cb_flags_set`, `bpf_sock_ops_cb_flags_set`, `bpf_test_access_bpf_calls`, `bpf_test_delay`, `bpf_ktime_get_ns`, `bpf_cast_to_kern_ctx`, `bpf_core_cast`, plus 7 more.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`fentry/tcp_sendmsg_locked`, `sockops`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- The main risk is accidentally changing the verifier surface: program section names, map definitions, global symbols, or helper call order are often what the userspace test asserts.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
