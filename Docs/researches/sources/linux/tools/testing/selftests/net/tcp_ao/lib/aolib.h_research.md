# Research: sources/linux/tools/testing/selftests/net/tcp_ao/lib/aolib.h

## Purpose

`lib/aolib.h` is the shared public interface for the TCP-AO selftest library. It declares logging, setup, namespace, socket, TCP-AO key, counter, netstat, ftrace, and TCP repair helpers used by all TCP-AO test binaries.

## Important APIs and Data Structures

The header defines logging macros (`test_print`, `test_ok`, `test_fail`, `test_error`, `test_skip`, `test_xfail`), test initialization (`test_init`, `test_init2`, `__test_init`), synchronization (`synchronize_threads`), namespace helpers (`open_netns`, `unshare_open_netns`, `switch_ns`, `add_veth`, `add_vrf`), route/address helpers, and socket helpers (`test_listen_socket`, `test_connect_socket`, `test_wait_fd`, `test_server_run`, `test_client_verify`).

Important data structures include `union tcp_addr`, `struct tcp_ao_key_counters`, `struct tcp_ao_counters`, `struct tcp_counters`, `struct tcp_sock_queue`, and `struct tcp_sock_state`. It also defines `enum test_fault`, `enum test_needs_kconfig`, `test_cnt` counter bitmasks, `enum trace_events`, and `enum ftracer_op`.

## Control Flow

Most functions are declarations implemented by sibling library files, while inline helpers adapt address-family-specific behavior. Compile-time `IPV6_TEST` selects address constants, sockaddr types, family, and prefix defaults. The typical flow is: initialize the test harness, create paired namespaces and veth links, install routes, create sockets, add AO keys, connect/listen, exchange traffic, read counters, optionally trace events, and clean up through registered destructors.

## Dependencies

The header depends on Linux TCP UAPI definitions, SNMP counters, bits/stringify helpers, libc socket headers, and helper implementations in `setup.c`, `sock.c`, `utils.c`, `netlink.c`, `proc.c`, `repair.c`, `ftrace.c`, `ftrace-tcp.c`, and `kconfig.c`.

## Integration Points

Every TCP-AO selftest includes this header. It is the ABI between individual test programs and the common library archive `libaotst.a`, and it hides most IPv4/IPv6, namespace, counter, and key-preparation details from test sources.

## Risks

Because this header centralizes inline behavior, changes to address-family macros or default key parameters can affect the entire suite. The counter bitmask contract must stay aligned with the kernel and helper implementations. It also exposes many helpers that call `test_error` on failure, so callers often rely on process termination rather than local error recovery.

## Test and Build Signals

Build signals are successful compilation of every TCP-AO binary against this header and `libaotst.a`. Runtime signals are consistent kselftest logging, correct IPv4/IPv6 address selection, successful key verification, valid counter assertions, and cleanup through registered destructors.
