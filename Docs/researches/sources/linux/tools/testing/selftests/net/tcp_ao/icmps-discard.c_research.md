# Research: sources/linux/tools/testing/selftests/net/tcp_ao/icmps-discard.c

## Purpose

`icmps-discard.c` verifies the default RFC 5925 TCP-AO behavior for ICMP hard errors: incoming ICMPv4 destination-unreachable and ICMPv6 administratively-prohibited/port-unreachable messages matching an established AO connection should be ignored, the TCP connection should remain usable, and AO dropped-ICMP counters should increase.

## Important APIs and Data Structures

The file uses the same core helpers as the ICMP accept variant: `serve_interfered`, `server_fn`, `checksum4_nofold`, `checksum4_fold`, `set_ip4hdr`, `icmp_interfere4`, `set_ip6hdr`, `checksum6_nofold`, `icmp6_checksum`, `icmp6_interfere`, `get_rcv_nxt`, `icmp_interfere`, `send_interfered`, and `client_fn`.

Important state includes `packets_sent`, `icmps_sent`, `packets_nr`, `packet_size`, `tcpao_icmps`, address-family-specific destination-unreachable counter names, and before/after `struct tcp_counters` snapshots.

## Control Flow

The server listens with a matching TCP-AO key and default `accept_icmps=false`, accepts a client, enables receive-error reporting, snapshots counters, and runs `test_server_run` while ICMP interference is active. The client connects, sends verified data in a loop, obtains `rcv_nxt` using TCP repair mode, and sends crafted raw ICMP errors quoting the connection.

The default expectation is that the server survives the traffic quota, destination-unreachable counters increase, `TCPAODroppedIcmps` increases, and TCP-AO good plus dropped-ICMP counter assertions pass.

## Dependencies

The file depends on `aolib.h`, raw IPv4/IPv6 sockets, Linux ICMP headers, TCP repair socket options, TCP-AO socket options/counters, and privileged execution. It is built as both IPv4 and IPv6 binaries without `TEST_ICMPS_ACCEPT`.

## Integration Points

It exercises the kernel path that filters ICMP errors against TCP-AO master key tuples for established sockets. It integrates raw packet injection, proc netstat counters, socket AO counters, and the shared two-thread TCP-AO harness.

## Risks

The test depends on exact ICMP quote construction and current receive sequence values. If TCP repair access or raw sockets are restricted, the test fails before reaching AO semantics. Counter absence or naming changes can cause false failures even if the connection behavior is correct.

## Test and Build Signals

Build outputs `icmps-discard_ipv4` and `icmps-discard_ipv6`. Runtime success is server survival, increased destination-unreachable and `TCPAODroppedIcmps` counters, `TEST_CNT_GOOD | TEST_CNT_AO_DROPPED_ICMP` assertions, and no client disconnect.
