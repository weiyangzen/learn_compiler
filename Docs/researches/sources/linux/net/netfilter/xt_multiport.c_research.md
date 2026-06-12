# Research: sources/linux/net/netfilter/xt_multiport.c

## Purpose
`xt_multiport.c` implements the `multiport` match, compactly matching multiple transport ports or port ranges.

## Important APIs/data structures
The module consumes revisioned multiport info structs with flags selecting source, destination, or either side. Helpers parse transport ports and evaluate lists/ranges. `multiport_mt_check()` and `multiport_mt6_check()` validate protocol use and count bounds. `multiport_mt_reg[]` registers IPv4/IPv6 entries.

## Control flow
Rule insertion verifies that the enclosing rule protocol supports ports and that the port list/range encoding is valid. Packet matching rejects non-initial fragments, reads source and destination ports from the transport header, and applies source/destination/either matching semantics.

## Dependencies
Dependencies include x_tables, transport header access, IPv4/IPv6 iptables entry metadata, and protocol constants for TCP, UDP, UDP-Lite, SCTP, and DCCP.

## Integration points
Aliases `ipt_multiport` and `ip6t_multiport` expose the match. It reduces rule explosion for common multi-service port policies.

## Risks
Protocol validation must prevent interpreting non-port protocols as port-bearing headers. Range encoding consumes list slots and must remain compatible across revisions. Fragment/truncation behavior must fail closed.

## Test/build signals
Build requires xtables and transport header definitions. Tests should cover source-only, destination-only, either-direction matching, ranges, maximum count, invalid protocols, fragments, truncated headers, and IPv4/IPv6 insertion.
