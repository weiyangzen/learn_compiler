# Research: sources/linux/tools/testing/selftests/net/tcp_ao/connect.c

## Purpose

`connect.c` is the basic positive TCP-AO connectivity selftest. It verifies that a client and server with matching TCP-AO keys can connect, exchange data, and increment TCP-AO good-packet counters.

## Important APIs and Data Structures

The test uses `server_fn`, `client_fn`, and `main`. The server creates a listening socket with `test_listen_socket`, installs a default TCP-AO key with `test_add_key`, accepts one connection, and runs `test_server_run`. The client creates a TCP socket, installs the matching key, connects with `test_connect_socket`, sends verified traffic through `test_client_verify`, and compares counters.

Important data structures come from `aolib.h`: `struct netstat`, `struct tcp_counters`, and the per-key counter array inside `tcp_counters.ao.key_cnts`.

## Control Flow

`main` calls `test_init(2, server_fn, client_fn)`, which starts the paired namespace/thread test harness. The server prepares first, both sides synchronize, the client connects, both sides synchronize again, and the client sends 20 packets of 100 bytes. The client snapshots `/proc` netstat counters and socket/key counters before and after traffic, prints netstat differences, and asserts `TEST_CNT_GOOD`.

## Dependencies

The file depends on `aolib.h`, the default TCP-AO algorithm/password, TCP-AO kernel support, net namespace/veth setup from the helper library, `/proc/thread-self/net/*` counters, and the Makefile's IPv4/IPv6 dual compilation.

## Integration Points

This is the baseline functional test for the TCP-AO suite. Other tests assume the same harness, key-add helpers, counter checks, and client/server synchronization model.

## Risks

Because it is a positive path, failures can come from general namespace setup, route setup, missing TCP-AO support, key installation, or data-plane authentication. The server currently calls `test_fail` if `test_server_run` returns, so the expected lifecycle is driven by the client-side verification and harness termination.

## Test and Build Signals

Build outputs `connect_ipv4` and `connect_ipv6`. Runtime success includes a connected socket, successful data verification, increased `TCPAOGood`, `TEST_CNT_GOOD` counter assertions, and a final `test_ok` message summarizing counter movement.
