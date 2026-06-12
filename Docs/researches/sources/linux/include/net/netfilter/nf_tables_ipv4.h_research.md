# Research: sources/linux/include/net/netfilter/nf_tables_ipv4.h

## Purpose
Provides inline helpers that populate nftables packet metadata for IPv4 packets, including ordinary, validated, and ingress-specific paths.

## Important APIs/Data Structures
`nft_set_pktinfo_ipv4()` trusts existing skb IPv4 header state and fills protocol, ethertype, network offset, transport offset, and fragment offset. `__nft_set_pktinfo_ipv4_validate()` validates version, IHL, total length, and transport offset at an arbitrary network-header offset. `nft_set_pktinfo_ipv4_validate()` falls back to unspecified metadata on failure. `nft_set_pktinfo_ipv4_ingress()` performs pull/length checks and increments IPv4 error stats on malformed ingress packets.

## Control Flow
The packet path initializes `nft_pktinfo`; validation helpers read the IPv4 header, reject malformed lengths or versions, set L4 protocol metadata, and record fragment offset. Ingress validation additionally updates truncated or header-error MIB counters before returning failure.

## Dependencies
Depends on `nf_tables.h`, `net/ip.h`, skb header helpers, IPv4 header fields, byte-order helpers, and IP statistics macros.

## Integration Points
Used by nftables IPv4 family and inet ingress paths before expression evaluation that depends on `pkt->tprot`, `thoff`, `nhoff`, or fragment status.

## Risks
Transport offset differs between validated path (`skb_network_offset() + nhoff + thoff`) and direct path assumptions, so callers must pass the right offset context. Malformed packets must switch to unspecified metadata to avoid expressions reading invalid headers.

## Test/Build Signals
Runtime signals include correct metadata for normal IPv4 packets, rejection of bad IHL/version/length packets, and incremented `INTRUNCATEDPKTS` or `INHDRERRORS` counters on ingress failures.
