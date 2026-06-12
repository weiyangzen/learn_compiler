# Research: sources/linux/net/ipv6/exthdrs_offload.c

## Purpose
`exthdrs_offload.c` marks IPv6 routing, destination-options, and hop-by-hop extension headers as GSO extension headers. It is a small registration file that teaches inet6 offload code that these headers can be traversed during segmentation.

## Important APIs/data structures
The only data structures are three `struct net_offload` instances: `rthdr_offload`, `dstopt_offload`, and `hbh_offload`, each with `INET6_PROTO_GSO_EXTHDR`. The public init entry point is `ipv6_exthdrs_offload_init()`.

## Control flow
Initialization registers routing-header offload first, destination-options second, and hop-by-hop third. If any registration after the first fails, the function unregisters earlier entries before returning the error.

## Dependencies
The file depends on inet6 offload registration (`inet6_add_offload()`/`inet6_del_offload()`), protocol numbers, and local offload definitions from `ip6_offload.h`.

## Integration points
IPv6 GSO code consults the inet6 offload table while walking protocol headers. These registrations allow packets carrying extension headers to continue through GSO parsing instead of being treated as opaque payload too early.

## Risks
The file has no exit function in this source; it appears intended for core init rather than a standalone unloadable module. Registration ordering matters only for rollback correctness.

## Test/build signals
Build signals are successful calls to `ipv6_exthdrs_offload_init()` during IPv6 offload initialization. Tests should check GSO on packets with routing, destination-options, and hop-by-hop headers and failure-injection rollback for each registration step.
