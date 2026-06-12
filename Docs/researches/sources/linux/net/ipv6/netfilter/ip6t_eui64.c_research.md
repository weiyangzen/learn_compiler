# Research: sources/linux/net/ipv6/netfilter/ip6t_eui64.c

## Purpose
`ip6t_eui64.c` implements the IPv6 xtables `eui64` match. It verifies that the lower 64 bits of the IPv6 source address correspond to the Ethernet source MAC transformed into an EUI-64 identifier.

## Important APIs/Data Structures
The module registers one `struct xt_match` named `eui64`. It uses `struct sk_buff`, `struct ethhdr`, `struct ipv6hdr`, device type constants such as `ARPHRD_ETHER`, and Ethernet protocol constant `ETH_P_IPV6`.

## Control Flow
The match requires an Ethernet device, a set MAC header, and enough MAC header length. It builds the expected EUI-64 value from the Ethernet source address by inserting `ff:fe` and flipping the universal/local bit, then compares it to `ipv6_hdr(skb)->saddr.s6_addr + 8`. Non-Ethernet or mismatched packets return false; missing MAC header data hotdrops.

## Dependencies
Dependencies include Ethernet device/header definitions, IPv6 header access, skb MAC-header helpers, and xtables match registration.

## Integration Points
The match is valid on `PRE_ROUTING`, `LOCAL_IN`, and `FORWARD`, where received Ethernet headers are expected to be available. It is built via `CONFIG_IP6_NF_MATCH_EUI64`.

## Risks
The match assumes Ethernet framing and is not useful on non-Ethernet L2 devices. Hotdrop on missing MAC header prevents ambiguous evaluation but can drop packets if invoked in an unexpected hook or skb state.

## Test/Build Signals
Build signals include registration of the `eui64` match. Runtime signals include true matches for SLAAC EUI-64 style addresses derived from the source MAC, false for privacy/random interface identifiers, and hotdrop for malformed skb MAC header state.
