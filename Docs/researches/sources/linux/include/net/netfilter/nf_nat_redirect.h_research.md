# Research: sources/linux/include/net/netfilter/nf_nat_redirect.h

## Purpose
Declares helpers for redirect NAT, which rewrites traffic toward a local address for IPv4 or IPv6 according to a NAT range and hook context.

## Important APIs/Data Structures
`nf_nat_redirect_ipv4()` and `nf_nat_redirect_ipv6()` accept an sk_buff, NAT range, and hook number and return a netfilter verdict-style unsigned int.

## Control Flow
A redirect rule invokes the family helper from a netfilter hook. The helper chooses the local redirect target for that family and installs/applies destination NAT through the NAT subsystem.

## Dependencies
Depends on sk_buffs and UAPI NAT range definitions.

## Integration Points
Used by nftables and xtables redirect targets, layered over the central NAT setup and packet manipulation APIs.

## Risks
Hook number controls which local address is valid for redirection. Incorrect use can redirect in the wrong routing phase or produce unreachable local destinations.

## Test/Build Signals
Runtime signals include redirected packets reaching local sockets for IPv4 and IPv6 and correct verdict propagation from NAT setup.
