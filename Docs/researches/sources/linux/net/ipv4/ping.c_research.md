# Research: sources/linux/net/ipv4/ping.c

## Purpose
This file implements Linux ping sockets for ICMP echo traffic. Ping sockets let permitted users send and receive echo requests without full raw-socket privileges, while reusing datagram routing, error, receive, and procfs infrastructure.

## Important APIs and data structures
- `struct ping_table` is the global hash table keyed by ICMP echo identifier and network namespace.
- `ping_get_port()` and `ping_unhash()` allocate and release ICMP identifiers in the hash table.
- `ping_lookup()` finds a matching IPv4 or IPv6 ping socket for received echo replies or errors.
- `ping_init_sock()`, `ping_bind()`, `ping_v4_sendmsg()`, `ping_recvmsg()`, `ping_rcv()`, and `ping_err()` implement socket lifecycle and I/O behavior.
- `struct proto ping_prot` wires ping sockets into the inet protocol layer.
- Procfs support exposes `/proc/net/icmp` through seq operations.

## Control flow
Socket initialization checks the caller's effective or supplementary group IDs against the per-net `ping_group_range`; IPv6 sockets are marked IPv6-only. Binding validates local address scope, device binding, and nonlocal-bind rules, then allocates the requested or rover-selected identifier. Incoming ICMP echo replies push the ICMP header back onto the skb, look up by echo ID, local address, family, and bound device, and queue the skb to the socket or drop it when unmatched.

Send path first consumes and validates the user-supplied ICMP header, allowing only echo and extended echo request types with code zero. `ping_v4_sendmsg()` resolves destination and options, applies cgroup connect hooks and control messages, builds a `flowi4`, routes the packet, enforces broadcast permission, appends payload data with `ping_getfrag()`, finalizes the ICMP checksum in `ping_v4_push_pending_frames()`, and pushes the IPv4 frame. Error handling maps ICMP/ICMPv6 errors to socket errors, updates PMTU or redirects, and optionally queues extended errors.

## Dependencies
The file depends on inet sockets, UDP-style disconnect/connect helpers, IPv4 routing and options, ICMP/ICMPv6 headers, group credential APIs, BPF cgroup connect hooks, skb receive queues, checksum helpers, procfs seq files, and optional IPv6 callbacks through `pingv6_ops`.

## Integration points
`ping_prot` is registered by higher-level inet initialization code. ICMP receive paths call `ping_rcv()` and error paths call `ping_err()`. IPv6 code supplies operations through `pingv6_ops`. Proc initialization registers per-net `/proc/net/icmp`.

## Risks
Identifier allocation is global per net namespace and guarded by one spinlock, so high churn can contend. Correct delivery depends on matching address family, bound address, device indexes, and reuse semantics. The source snapshot includes duplicated lines in `ping_lookup()` and `__ping_queue_rcv_skb()`, which would be a build/review concern in this tree. Sendmsg consumes the user ICMP header from the iterator before routing, so error paths after that point cannot leave the iterator untouched.

## Test and build signals
Build coverage should include IPv4 ping sockets with and without procfs, plus optional IPv6. Runtime checks should cover group-range permission enforcement, automatic and explicit identifier binding, address/device-bound delivery, echo and extended echo send validation, broadcast permission denial, PMTU/error queue behavior, `/proc/net/icmp` output, and unmatched packet drops.
