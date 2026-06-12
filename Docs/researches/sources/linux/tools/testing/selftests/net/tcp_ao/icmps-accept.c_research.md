# Research: sources/linux/tools/testing/selftests/net/tcp_ao/icmps-accept.c

## Purpose

`icmps-accept.c` builds the TCP-AO ICMP interference test with `TEST_ICMPS_ACCEPT` enabled by the Makefile. It verifies the behavior when an AO-protected established connection is configured to accept relevant ICMP hard errors instead of silently discarding them.

## Important APIs and Data Structures

Server-side helpers are `serve_interfered` and `server_fn`; client-side helpers are `send_interfered` and `client_fn`. Packet construction helpers include `checksum4_nofold`, `checksum4_fold`, `set_ip4hdr`, `icmp_interfere4`, `set_ip6hdr`, `checksum6_nofold`, `icmp6_checksum`, `icmp6_interfere`, `get_rcv_nxt`, and `icmp_interfere`.

The important constants are `packets_nr=20`, `packet_size=100`, `tcpao_icmps=TCPAODroppedIcmps`, address-family-specific destination-unreachable counter names, and socket error options `IP_RECVERR` or `IPV6_RECVERR`.

## Control Flow

The server listens, enables `accept_icmps` through `test_set_ao_flags`, installs a TCP-AO key, accepts the client, enables IP receive-error reporting, and then calls `serve_interfered`. The client connects with a matching AO key, repeatedly sends verified traffic, reads the receive-next sequence using TCP repair mode, and injects raw ICMP/ICMPv6 unreachable packets that quote the active TCP flow.

With `TEST_ICMPS_ACCEPT`, `serve_interfered` expects the server to observe a hard error rather than survive indefinitely, and it expects the dropped-ICMP AO counter behavior to reflect accepted ICMP policy.

## Dependencies

The file depends on raw sockets, TCP repair access for `TCP_QUEUE_SEQ`, TCP-AO info/key options, netstat and TCP counter helpers, Linux ICMP/ICMPv6 headers, and the Makefile define `-DTEST_ICMPS_ACCEPT`. It is built for IPv4 and IPv6.

## Integration Points

It integrates TCP-AO policy flags with the kernel ICMP error handling path for established AO connections. It shares the same source body as `icmps-discard.c`; the Makefile define changes the expected result macros.

## Risks

Raw ICMP injection requires privileges and precise quoted TCP sequence/port fields. Counter names differ by address family, and receive-error behavior can be sensitive to kernel ICMP handling details. Because this source is identical to `icmps-discard.c`, the build define is essential context for interpreting the report.

## Test and Build Signals

Build outputs `icmps-accept_ipv4` and `icmps-accept_ipv6` with `TEST_ICMPS_ACCEPT`. Runtime success includes destination-unreachable counter increments, expected server hard-error behavior, correct TCP-AO good counters, and policy-appropriate handling of `TCPAODroppedIcmps`.
