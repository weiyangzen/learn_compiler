# Research: sources/linux/net/ipv6/ip6_checksum.c

## Purpose
`ip6_checksum.c` provides generic IPv6 pseudo-header checksum support and a helper for setting UDP checksums on IPv6 UDP packets, especially UDP tunnel packets.

## Important APIs/Data Structures
`csum_ipv6_magic()` computes the IPv6 pseudo-header checksum when the architecture has not supplied `_HAVE_ARCH_IPV6_CSUM`. It folds source address, destination address, payload length, next-header protocol, and an existing checksum accumulator.

`udp6_set_csum()` updates `struct udphdr::check` based on `nocheck`, GSO state, `CHECKSUM_PARTIAL`, and local checksum offload state. It uses `udp_v6_check()`, `lco_csum()`, and skb checksum metadata.

## Control Flow
The checksum function performs 32-bit ones-complement additions over all eight IPv6 address words, then length and protocol, explicitly propagating carry after each addition before folding.

`udp6_set_csum()` sets a zero checksum when `nocheck` is requested. For GSO it stores the complemented pseudo-header checksum. For partial-checksum skbs it uses local checksum offload contribution and mangles zero to `CSUM_MANGLED_0`. Otherwise it converts the skb to `CHECKSUM_PARTIAL`, sets checksum start/offset, and stores the complemented pseudo-header checksum for hardware or later software completion.

## Dependencies
The file depends on IPv6 checksum declarations, UDP helpers, skb checksum state, and architecture checksum support. `csum_ipv6_magic()` is compiled only when the architecture does not provide its own implementation.

## Integration Points
UDP tunnel transmit paths call `udp6_set_csum()` when preparing outer UDP headers. Upper protocols and checksum code use exported `csum_ipv6_magic()` where an architecture-specific implementation is unavailable.

## Risks
The IPv6 UDP zero-checksum rules are context sensitive; callers must pass `nocheck` only when legal for their tunnel/protocol. Incorrect skb checksum metadata can lead to packets with bad checksums even when the pseudo-header value is correct. The generic checksum path must preserve carry behavior exactly.

## Test/Build Signals
Build signals include successful compilation on architectures without `_HAVE_ARCH_IPV6_CSUM` and with UDP/IPv6 enabled. Runtime signals include valid checksums for normal UDPv6, UDP tunnel packets, GSO packets, and `CHECKSUM_PARTIAL` packets.
