# Research: sources/linux/tools/testing/selftests/net/reuseport_addr_any.c

## Purpose

`reuseport_addr_any.c` verifies that sockets bound to a specific local address are selected before `SO_REUSEPORT` sockets bound to the wildcard address. It covers UDP, TCP, IPv4, IPv6, and IPv4-mapped IPv6 cases.

## Important APIs/Data Structures

- Constants define `127.0.0.1`, `::1`, `::ffff:127.0.0.1`, and port 8888.
- `build_rcv_fd()` creates reuseport receive sockets for a family/protocol/address.
- `connect_and_send()` sends one byte to the appropriate loopback destination.
- `receive_once()` uses epoll and accept/recv for TCP or recv for UDP.
- `run_one_test()` creates wildcard sockets before and after one specific-address socket.

## Control Flow

For each protocol, the program builds a group with IPv4 wildcard sockets, IPv6 wildcard sockets, one specific-address socket, and more wildcard sockets. It sends one packet/connection and asserts that the epoll-ready fd is the specific socket. The scenario is repeated for IPv4, IPv6, and IPv4-mapped IPv6.

## Dependencies

It depends on loopback, IPv4/IPv6 sockets, `SO_REUSEPORT`, epoll, and TCP listen/accept support.

## Integration Points

The shell wrapper runs this binary through `in_netns.sh`, isolating the fixed port. The test targets kernel socket lookup and reuseport selection priority.

## Risks

Fixed port 8888 can conflict outside a namespace. The IPv4-mapped case requires IPv6 sockets that can accept mapped IPv4 traffic. Very small epoll timeout in `receive_once()` can expose timing issues on slow systems.

## Test/Build Signals

Each scenario prints `pass`; final success prints `SUCCESS`. Any wrong receive socket exits nonzero with `received on an unexpected socket`.
