# Research: sources/linux/include/net/inet_sock.h

## Purpose
Defines the core INET socket structure, IP options, request socket extension, corking state, socket flags, and helpers for address binding, state reads, hashing, and nonlocal bind policy.

## Important APIs/Data Structures
`struct ip_options` and `ip_options_rcu` represent compiled IPv4 options. `struct inet_request_sock` extends request sockets with addresses, ports, scaling/SACK/ECN flags, mark, and IPv4/IPv6 options. `struct inet_cork`, `inet6_cork`, and `inet_cork_full` store pending transmit/cork state. `struct inet_sock` embeds `struct sock`, optional IPv6 info, demux fields, flags, addresses, ports, TTL/TOS/PMTU/multicast settings, local port range, multicast list, and cork state. Flag macros and helpers expose cmsg flags and INET boolean bits.

## Control Flow
Socket setup initializes `inet_sock`, bind/connect paths inspect nonlocal bind and device policy, transmit paths use cork and options state, and request sockets carry handshake-derived parameters. Lockless readers use `inet_sk_state_load()` paired with state stores. Hashing uses `__inet_ehashfn()` on address/port tuples.

## Dependencies
Depends on bitops, jhash, netdevice, flow keys, DSCP helpers, socket/request structures, namespace hash secrets, TCP states, and l3mdev helpers.

## Integration Points
Used by IPv4/IPv6 TCP, UDP, raw sockets, route lookup, socket options, multicast, IP corking, request sockets, bind conflict code, and flow construction.

## Risks
`struct sock` and optional IPv6 pointer must remain first members for casts. `sk_to_full_sk()` hides request and timewait sockets from callers expecting full sockets. Bit flags are shared by IPv4 and IPv6 cmsg/socket options. Nonlocal bind policy combines sysctl and per-socket flags.

## Test/Build Signals
Signals include socket option behavior, bind/connect address validation, multicast settings, corked sendmsg paths, SYN request option propagation, lockless state readers, and sparse checks for DSCP typing.
