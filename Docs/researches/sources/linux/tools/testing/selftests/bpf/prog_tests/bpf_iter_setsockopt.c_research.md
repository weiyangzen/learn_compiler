# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_iter_setsockopt.c

## Purpose

This file tests that a TCP BPF iterator can walk listening and established sockets and change their congestion-control algorithm with BPF-side `setsockopt` logic. It verifies both normal iteration and an iterator retry path controlled by BPF `.bss`.

## Important APIs/data structures

- Skeletons: `bpf_iter_setsockopt`, `bpf_cubic`, and `bpf_dctcp`.
- Struct ops attachment through `bpf_map__attach_struct_ops()` for the BPF TCP congestion-control implementations.
- Iterator APIs: `bpf_program__attach_iter()` and `bpf_iter_create()`.
- Network helper APIs: `start_server()`, `start_reuseport_server()`, `connect_to_fd()`, and `free_fds()`.
- Socket APIs: `setsockopt(TCP_CONGESTION)`, `getsockopt(TCP_CONGESTION)`, `getsockname()`, `accept()`, and network namespace setup with `unshare(CLONE_NEWNET)`.

## Control flow

`serial_test_bpf_iter_setsockopt()` creates a private network namespace, brings loopback up, loads the iterator skeleton, and attaches its `change_tcp_cc` iterator. It then loads and attaches BPF cubic and DCTCP struct-ops maps. `do_bpf_iter_setsockopt()` creates one normal listening TCP socket, many established connections to it, and many reuseport listeners. It first sets all candidate sockets to `bpf_cubic`, stores the listening ports in BPF `.bss`, creates an iterator fd from the attached iterator link, and reads it until completion or until `EAGAIN` retry resolves.

After iterator execution, userspace checks every reuseport listener, the non-reuseport listener, all client-side established sockets, and all accepted sockets with `getsockopt(TCP_CONGESTION)`, expecting `bpf_dctcp`. The driver runs once with `random_retry = true` and once with it false.

## Dependencies

The file depends on `test_progs.h`, `network_helpers.h`, generated skeletons for BPF TCP congestion controls, IPv6 loopback, `ip link set dev lo up`, and kernel support for BPF struct-ops TCP congestion control and TCP socket iterators. It is serial because it creates a new network namespace and manipulates congestion-control registrations.

## Integration points

The exported entrypoint is `serial_test_bpf_iter_setsockopt()`. It integrates with BPF selftests by combining struct-ops TCP congestion-control programs with a BPF socket iterator program. BPF `.bss` fields communicate port filters and retry behavior from userspace to the iterator program.

## Risks

The test allocates 256 reuseport listeners and 256 established connections, so fd limits and local networking constraints matter. If namespace creation, loopback setup, or congestion-control struct-ops registration fails, later assertions are not meaningful. The `check_bpf_dctcp()` helper reuses one `socklen_t` variable through a loop; if a platform modifies it unexpectedly, repeated getsockopt checks could become brittle.

## Test/build signals

Build success requires all three skeleton headers. Runtime success requires network namespace setup, BPF cubic and DCTCP attachment, iterator fd creation, iterator read completion, and every socket reporting `bpf_dctcp` afterward.
