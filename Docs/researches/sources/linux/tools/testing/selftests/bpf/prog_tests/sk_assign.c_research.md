# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sk_assign.c

## Purpose
This test validates that a TC BPF socket-assign program can redirect traffic to a socket even when packet destination port or address does not match the bound socket.

## Important APIs/data structures
- Constants define `BIND_PORT`, `CONNECT_PORT`, fake destination address `TEST_DADDR`, netns path, and pinned `SERVER_MAP_PATH`.
- `configure_stack()` checks `tc -V`, creates a new netns, configures loopback/local routes, installs clsact qdisc, and attaches the TC BPF object.
- `struct test_sk_cfg` describes family, socket type, address storage, and address-rewrite mode for each subtest.
- `run_test()` connects/sends data and validates server receipt and local port expectations.

## Control flow
The entry point saves the original network namespace, configures the isolated stack, opens the pinned server map, and iterates IPv4/IPv6 TCP/UDP port and address redirect cases. Each subtest starts a server bound to `BIND_PORT`, updates the server fd into the BPF map, prepares a client destination at `CONNECT_PORT` with optional rewritten address, sends data, and verifies the server receives it. TCP accepted sockets should show `CONNECT_PORT`; UDP remains at `BIND_PORT`. Cleanup unlinks the pinned map and restores the original netns.

## Dependencies
Requires `tc`, `ip`, network namespace permissions, clsact/TC BPF support, compiled TC BPF object (`test_sk_assign_libbpf.bpf.o` or fallback), and pinned map access under `/sys/fs/bpf/tc/globals`.

## Integration points
This is a full network/TC integration test using shell commands, netns operations, pinned maps, and socket helpers. It chooses the BPF object based on whether `tc` reports libbpf support.

## Risks
External command availability and privileges are major sources of failure. Fixed ports and pinned map path can collide with stale state. Cleanup must restore the original netns or later tests may run in the wrong namespace.

## Test/build signals
Pass requires stack configuration, server map lookup/update, successful data redirection for all enabled subtests, expected local port observations, pinned map unlink, and netns restoration.
