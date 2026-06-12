# Research: sources/linux/include/net/netfilter/nf_socket.h

## Purpose
Declares slow-path socket lookup helpers used by netfilter expressions that match packets against local IPv4 or IPv6 sockets.

## Important APIs/Data Structures
`nf_sk_lookup_slow_v4()` and `nf_sk_lookup_slow_v6()` take a network namespace, skb, and ingress device and return a referenced or discoverable `struct sock` pointer according to implementation rules.

## Control Flow
A socket-match or transparent-proxy path calls the family helper when fast metadata is insufficient. The lookup inspects packet headers and device context to find a matching local socket.

## Dependencies
Depends on `struct sock`, network namespaces, sk_buffs, and net devices.

## Integration Points
Supports nft/xt socket matching and transparent proxy decisions that need a kernel socket association for a packet.

## Risks
Slow socket lookup can be expensive and must handle fragmented or malformed packets. Returned socket lifetime and reference semantics must be honored by callers.

## Test/Build Signals
Runtime signals include socket match behavior for IPv4 and IPv6 packets, transparent socket discovery, and safe handling when no socket exists.
