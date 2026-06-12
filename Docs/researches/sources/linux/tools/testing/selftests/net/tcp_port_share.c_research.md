# Research: sources/linux/tools/testing/selftests/net/tcp_port_share.c

## Purpose
This kselftest verifies TCP bind-bucket port sharing behavior for IPv4 and IPv6. It checks that an ephemeral port selected during connect can be blocked by an explicit bind on another local address, later reused after the blocker closes, and remains blocked after a connected socket is disconnected and rebound.

## Important APIs/Data Structures
- `struct sockaddr_inet` wraps IPv4/IPv6 sockaddr storage, length, and printable address string.
- `disconnect()` calls `connect(AF_UNSPEC)` to disconnect a TCP socket.
- `getsockname_port()` extracts the assigned local port.
- `make_inet_addr()` builds IPv4 or IPv6 socket addresses and printable strings.
- `FIXTURE_VARIANT(tcp_port_share)` supplies address-family-specific destination, source, and blocking bind addresses.
- `can_reuse_port_after_bind_and_close` and `port_block_after_disconnect` are the two fixture tests.

## Control Flow
Fixture setup unshares a new network namespace, brings loopback up, assigns the IPv6 documentation addresses to `lo`, and constrains `ip_local_port_range` to the single `SRC_PORT`. Each test starts a listener on `DST_PORT`, connects `c1` using `IP_BIND_ADDRESS_NO_PORT` so it receives `SRC_PORT`, then manipulates another socket bound to `bind_ip:SRC_PORT` to test whether a second source address can or cannot connect using that same ephemeral port.

The second test disconnects `c1` with `AF_UNSPEC`, reuses it as the blocking bind socket, triggers bind-bucket state changes with an additional bind/close, and verifies the second connection fails with `EADDRNOTAVAIL`.

## Dependencies
The file depends on `kselftest_harness.h`, network namespace support, loopback, IPv4 and IPv6 TCP, `IP_BIND_ADDRESS_NO_PORT`, and write access to `/proc/sys/net/ipv4/ip_local_port_range` in the namespace.

## Integration Points
This is a standalone kselftest harness binary. It directly targets kernel TCP bind bucket reuse and port-address bucket state transitions.

## Risks
The test forces the ephemeral port range to a single port, so any unexpected socket left open in the namespace can disturb results. IPv6 variants require the documentation addresses to be assigned successfully. It assumes `SOL_IP/IP_BIND_ADDRESS_NO_PORT` works for both IPv4 and IPv6 sockets in this context.

## Test/Build Signals
`TEST_HARNESS_MAIN` runs both tests across IPv4 and IPv6 variants. Passing signals are harness success for all variants, expected `SRC_PORT` assignment, successful reuse after blocker close, and expected `EADDRNOTAVAIL` while blocked.
