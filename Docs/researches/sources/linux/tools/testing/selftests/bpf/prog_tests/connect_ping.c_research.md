# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/connect_ping.c

## Purpose
Tests cgroup connect behavior for datagram ICMP and ICMPv6 sockets, including optional bind handling.

## Important APIs/data structures
Uses `connect_ping` skeleton, cgroup helpers, `socket(AF_INET/AF_INET6, SOCK_DGRAM, IPPROTO_ICMP/IPPROTO_ICMPV6)`, and fixed IPv6 bind address `2001:db8::1`. BSS fields control bind behavior and capture observed address data.

## Control flow
The main test creates a cgroup, loads/attaches the skeleton, and runs subtests over IPv4/IPv6 and bind/no-bind modes. Each subtest clears BSS, creates an ICMP datagram socket, optionally drives bind behavior through BPF, connects to loopback, and checks BPF-recorded outcomes.

## Dependencies
Requires cgroup connect hooks, raw-ish datagram ICMP socket permissions, IPv4/IPv6 loopback, and generated skeleton support.

## Integration points
Links cgroup address-manipulation hooks with ping socket connect paths.

## Risks
ICMP datagram permissions and IPv6 availability vary by environment.

## Test/build signals
Success is clean connect path execution and expected BSS state for bind and address rewrite observations.
