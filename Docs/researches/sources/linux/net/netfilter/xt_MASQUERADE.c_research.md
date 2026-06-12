# Research: sources/linux/net/netfilter/xt_MASQUERADE.c

## Purpose
`xt_MASQUERADE.c` implements the `MASQUERADE` NAT target, performing automatic-source-address SNAT based on the outgoing interface.

## Important APIs/Data Structures
IPv4 uses `struct nf_nat_ipv4_multi_range_compat` and converts it to `struct nf_nat_range2`. IPv6 uses `struct nf_nat_range2` directly. Runtime calls `nf_nat_masquerade_ipv4()` or `nf_nat_masquerade_ipv6()`.

## Control Flow
Checkentry rejects explicit mapped IP ranges and validates a single IPv4 range, then acquires conntrack support. Runtime builds the NAT range and delegates masquerade setup to nf_nat helpers. Module init registers targets, then registers masquerade inet notifiers; module exit unregisters targets and notifiers.

## Dependencies
The file depends on x_tables, nf_nat, nf_nat_masquerade, conntrack namespace references, and optional IPv6.

## Integration Points
The target is registered in the nat table at `POST_ROUTING` for IPv4 and IPv6. Masquerade notifiers handle address/device changes that affect existing mappings.

## Risks
Notifier registration failure must unregister targets. Conntrack references must be balanced. Explicit `MAP_IPS` is invalid because masquerade derives the address dynamically.

## Test/Build Signals
Build with NAT, conntrack, and optional IPv6. Test postrouting-only insertion, invalid MAP_IPS/rangesize, interface address changes, rule deletion, and NAT behavior on egress.
