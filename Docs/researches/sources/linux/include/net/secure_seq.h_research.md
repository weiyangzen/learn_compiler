# Research: sources/linux/include/net/secure_seq.h

## Purpose
This header declares secure sequence-number, timestamp-offset, and ephemeral-port hash helpers for TCP/IPv4 and TCP/IPv6.

## Important APIs/data structures
- `union tcp_seq_and_ts_off` exposes a 64-bit hash as separate 32-bit TCP initial sequence and timestamp offset values.
- `secure_ipv4_port_ephemeral()` and `secure_ipv6_port_ephemeral()` compute per-flow ephemeral port hash material.
- `secure_tcp_seq_and_ts_off()` and `secure_tcpv6_seq_and_ts_off()` compute per-net sequence/timestamp material.
- `secure_tcp_seq()` and `secure_tcpv6_seq()` are init-net convenience wrappers returning only the sequence number.

## Control flow
Callers pass source/destination addresses and ports to the secure helpers. The wrappers call the per-net helpers using `init_net`, then return the sequence half of the combined result.

## Dependencies
The header depends on Linux integer/endian types and forward-declared `struct net`; it references global `init_net`.

## Integration points
TCP connection setup and port selection code use these helpers to avoid predictable sequence numbers and port choices. Per-net variants allow network namespace isolation.

## Risks
Security depends on the implementation behind these declarations using strong keyed hashing and namespace-specific state. Wrappers tied to `init_net` are inappropriate for non-init network namespaces.

## Test/build signals
Build signals are callers in TCP/IPv4 and TCP/IPv6. Runtime signals include non-repeating ISN/timestamp offsets across flows, namespace-aware behavior through the per-net APIs, and ephemeral-port distribution tests.
