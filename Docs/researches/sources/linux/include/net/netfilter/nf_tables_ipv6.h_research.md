# Research: sources/linux/include/net/netfilter/nf_tables_ipv6.h

## Purpose
Provides inline helpers that populate nftables packet metadata for IPv6 packets, including extension-header traversal, validation, and ingress error accounting.

## Important APIs/Data Structures
`nft_set_pktinfo_ipv6()` uses `ipv6_find_hdr()` to locate the L4 protocol and transport offset. `__nft_set_pktinfo_ipv6_validate()` validates IPv6 version and payload length at a network-header offset when IPv6 is enabled. `nft_set_pktinfo_ipv6_validate()` falls back to unspecified metadata. `nft_set_pktinfo_ipv6_ingress()` pulls the IPv6 header, validates payload length, accounts truncated/header errors, and sets metadata.

## Control Flow
The helper reads or pulls the IPv6 header, checks version and payload length, walks extension headers with auth-header awareness, rejects bad offsets or missing protocol, then records ethertype, network offset, transport offset, L4 protocol, and fragment offset.

## Dependencies
Depends on IPv6 support, `ipv6_find_hdr()`, `ipv6_payload_len()`, inet6 device stats, nf_tables packet state, and IP6 statistics macros.

## Integration Points
Used by nftables IPv6 family and inet ingress paths so expressions can consume normalized packet metadata even when extension headers precede the transport header.

## Risks
IPv6 extension header traversal can fail or exceed `U16_MAX`; callers must honor unspecified metadata or error returns. When `CONFIG_IPV6` is disabled, validation helpers return failure, so inet-family code must account for that build case.

## Test/Build Signals
Runtime signals include correct metadata through extension headers, bad version/length rejection, `INTRUNCATEDPKTS` and `INHDRERRORS` updates on ingress failures, and build behavior with IPv6 disabled.
