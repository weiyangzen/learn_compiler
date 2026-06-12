# Research: sources/linux/tools/testing/selftests/bpf/progs/setget_sockopt.c

## Purpose

`setget_sockopt.c` is a cgroup socket option manipulation coverage file in the BPF selftests. It builds BPF bytecode for `lsm_cgroup/socket_post_create`, `cgroup/getsockopt`, `sockops` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `lsm_cgroup/socket_post_create`, `cgroup/getsockopt`, `sockops`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `sk_is_tcp`, `bpf_test_sockopt_flip`, `bpf_test_sockopt_int`, `bpf_test_socket_sockopt`, `bpf_test_ip_sockopt`, `bpf_test_ipv6_sockopt`, `bpf_test_tcp_sockopt`, `bpf_test_sockopt`, `binddev_test`, `test_tcp_maxseg`, `test_tcp_saved_syn`, `BPF_PROG`, plus 3 more.
- Local types: `sockopt_test`, `loop_ctx`.
- Observable globals: `nr_listen`, `nr_passive`, `nr_active`, `nr_connect`, `nr_binddev`, `nr_socket_post_create`, `nr_fin_wait1`.

## Control Flow

At runtime the loader attaches the program sections (`lsm_cgroup/socket_post_create`, `cgroup/getsockopt`, `sockops`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_test_sockopt_flip`, `bpf_getsockopt`, `bpf_setsockopt`, `bpf_test_sockopt_int`, `bpf_test_socket_sockopt`, `bpf_test_ip_sockopt`, `bpf_test_ipv6_sockopt`, `bpf_test_tcp_sockopt`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_core_read.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_test_sockopt_flip`, `bpf_getsockopt`, `bpf_setsockopt`, `bpf_test_sockopt_int`, `bpf_test_socket_sockopt`, `bpf_test_ip_sockopt`, `bpf_test_ipv6_sockopt`, `bpf_test_tcp_sockopt`, `bpf_strncmp`, `bpf_test_sockopt`, `bpf_loop`, `bpf_core_cast`, `bpf_skc_to_tcp_sock`.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`lsm_cgroup/socket_post_create`, `cgroup/getsockopt`, `sockops`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Socket programs depend on exact protocol, address-family, cgroup, and return-code semantics; broadening filters can affect unrelated traffic in the test namespace.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
