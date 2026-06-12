# Research: sources/linux/net/netfilter/nf_nat_redirect.c

## Purpose
`nf_nat_redirect.c` implements REDIRECT-style destination NAT for IPv4 and IPv6 by mapping packets to a local address on the incoming device or to loopback for locally generated packets.

## Important APIs/data structures
- `nf_nat_redirect_ipv4()` is the exported IPv4 redirect helper.
- `nf_nat_redirect_ipv6()` is the exported IPv6 redirect helper.
- `nf_nat_redirect()` builds the destination NAT range and calls `nf_nat_setup_info()`.
- `nf_nat_redirect_ipv6_usable()` filters candidate IPv6 interface addresses.

## Control flow
IPv4 redirect requires pre-routing or local-out. Local-out maps to `127.0.0.1`; pre-routing reads the first IPv4 address from the ingress device and drops if no address is available. IPv6 local-out maps to `::1`; pre-routing scans the ingress device address list for a non-mapped, non-tentative unless optimistic address with matching scope, then drops if none is found. Both families pass the selected address and original port range flags into destination NAT setup.

## Dependencies
The file depends on inet device address state, IPv6 address configuration, skb conntrack lookup, NAT setup, and x_tables/netfilter hook constants.

## Integration points
REDIRECT targets or nftables redirect expressions call these exported helpers. NAT core later applies the packet rewrite using the destination NAT state initialized here.

## Risks
Address selection is intentionally simple and can drop packets when the ingress device lacks a usable local address. IPv6 tentative/scope filtering must avoid redirecting to unusable addresses. Hook misuse is warned for IPv4 and would create incorrect local address selection.

## Test/build signals
Runtime tests should cover IPv4 and IPv6 pre-routing redirect, local-output redirect to loopback, device without address drop behavior, IPv6 tentative address filtering, and port range preservation. Build coverage should include IPv6-enabled and IPv6-disabled configurations.
