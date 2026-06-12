# Research: sources/linux/tools/testing/selftests/net/reuseport_dualstack.c

## Purpose

`reuseport_dualstack.c` verifies that IPv4 packets prefer AF_INET sockets when equivalent AF_INET and AF_INET6 `SO_REUSEPORT` sockets share a port and IPv6 sockets are not `IPV6_V6ONLY`. It covers UDP and TCP and different socket creation orders.

## Important APIs/Data Structures

- `build_rcv_fd()` creates groups of IPv4 or IPv6 reuseport sockets on port 8888.
- `send_from_v4()` sends one byte from an IPv4 socket to loopback.
- `receive_once()` accepts/receives from the epoll-ready socket.
- `test()` checks the ready socket's `SO_DOMAIN` and requires `AF_INET`.

## Control Flow

`main()` unshares a network namespace and brings loopback up. It builds mixed IPv4/IPv6 reuseport groups where IPv4 sockets are created before IPv6, IPv6 before IPv4, and large UDP groups crossing a lookup-path threshold. For each group it sends IPv4 traffic, receives once, verifies the selected socket domain is IPv4, and closes all fds.

## Dependencies

It depends on network namespace unshare, loopback, IPv4 and IPv6 sockets, `SO_REUSEPORT`, `SO_DOMAIN`, epoll, TCP listen/accept, and UDP receive paths.

## Integration Points

The test targets dual-stack socket lookup behavior in the reuseport implementation, including the fast UDP selection path mentioned in the file header.

## Risks

Fixed port 8888 is safe only because the test unshares its namespace. Systems without IPv6 support will fail setup. The test assumes IPv6 sockets are dual-stack by default unless configured otherwise by the environment or kernel defaults.

## Test/Build Signals

Scenario banners precede each group. Success prints `SUCCESS`; a wrong selected domain exits nonzero and reports that a v6 socket received IPv4 traffic.
