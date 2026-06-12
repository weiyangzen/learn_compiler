# Research: sources/linux/net/ipv4/netfilter/nf_tproxy_ipv4.c

## Purpose
This file provides IPv4 socket lookup and local-address helpers for Netfilter transparent proxying. It lets TPROXY logic find established sockets or listeners for redirected TCP/UDP traffic and handle TCP TIME_WAIT sockets safely.

## Important APIs and data structures
- `nf_tproxy_get_sock_v4()` is the exported TCP/UDP lookup entry point.
- `nf_tproxy_handle_time_wait4()` replaces a TIME_WAIT socket with a listener for a new TCP SYN when possible.
- `nf_tproxy_laddr4()` chooses the local address for redirection from a user-supplied address, the primary address on the input device, or the packet destination.
- `enum nf_tproxy_lookup_t` selects listener versus established lookup behavior.

## Control flow
For TIME_WAIT TCP sockets, the code reads the TCP header and, for a clean SYN, attempts a listener lookup using the supplied transparent local address and port or the packet destination tuple. If a listener is found, the TIME_WAIT socket is descheduled and dropped. Local address selection first honors explicit user configuration; otherwise it walks primary IPv4 addresses on the ingress device under RCU and falls back to the packet destination.

`nf_tproxy_get_sock_v4()` dispatches by protocol. TCP listener lookup calls `inet_lookup_listener()` and manually increments the returned socket reference if still alive; established lookup calls `inet_lookup_established()`. UDP lookup uses `udp4_lib_lookup()` and filters the returned socket based on whether the caller requested an established connected socket or a listener/wildcard receiver.

## Dependencies
The file depends on IPv4 header access, TCP/UDP socket lookup APIs, inet socket state, in-device address iteration, TIME_WAIT socket helpers, and Netfilter TPROXY declarations.

## Integration points
The three exported GPL symbols are consumed by IPv4 TPROXY targets/expressions and socket-matching code. The module metadata identifies it as the IPv4 transparent proxy support module.

## Risks
Socket reference lifetime is central: listener sockets need a successful refcount increment, while TIME_WAIT sockets must be put or descheduled on replacement. UDP filtering relies on TCP-style `sk_state == TCP_ESTABLISHED` to distinguish connected UDP sockets. Local-address fallback can choose the packet destination when the input device has no usable primary address.

## Test and build signals
Build with IPv4 TPROXY support should export the expected symbols. Runtime signals include listener and established lookups for TCP and UDP, SYN redirection away from TIME_WAIT sockets, wildcard UDP listener handling, explicit and implicit local-address selection, and no leaks on header parse failure or failed listener refcount increments.
