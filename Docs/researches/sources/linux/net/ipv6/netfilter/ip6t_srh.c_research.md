# Research: sources/linux/net/ipv6/netfilter/ip6t_srh.c

## Purpose
`ip6t_srh.c` implements the IPv6 xtables `srh` match for Segment Routing Headers. Revision 0 matches generic SRH fields, while revision 1 additionally matches previous, next, and last Segment Identifier addresses with masks.

## Important APIs/Data Structures
The module registers two `struct xt_match` entries named `srh` for revisions 0 and 1. Rule data is `struct ip6t_srh` or `struct ip6t_srh1`. Packet data is `struct ipv6_sr_hdr`, and address matching uses `struct in6_addr` plus `ipv6_masked_addr_cmp`. The macro `NF_SRH_INVF` applies inversion flags.

## Control Flow
Both revisions locate a routing header with `ipv6_find_hdr`, read the SRH, validate header length, require SRH type `IPV6_SRCRT_TYPE_4`, and reject impossible `segments_left > first_segment`. They then apply configured tests for next header, header length equality/greater/less, segments-left equality/greater/less, last-entry equality/greater/less, and tag. Revision 1 computes offsets for previous SID, next SID, and last SID based on `segments_left` and compares masked addresses when those flags are set.

## Dependencies
Dependencies include IPv6 extension-header parsing, Segment Routing definitions from `<net/seg6.h>`, xtables, `ip6t_srh.h`, `ip6_tables.h`, and skb safe header access.

## Integration Points
The match is selected by `CONFIG_IP6_NF_MATCH_SRH`. Userspace selects revision 0 or 1 according to requested fields, and the match is evaluated by legacy ip6tables through xtables.

## Risks
SID offset calculations depend on a valid SRH length and segment indexes; the code validates basic invariants but must still rely on safe skb header reads. Multiple relational flags can be configured together, making rules easy to make unsatisfiable. Inversion handling is per-field and must match userspace expectations.

## Test/Build Signals
Build signals include registering both `srh` revisions. Runtime signals include matching SRH type 4 packets, rejecting unknown match or inversion flags with `-EINVAL`, matching masked SID fields in revision 1, and false matches for malformed or non-SRH routing headers.
