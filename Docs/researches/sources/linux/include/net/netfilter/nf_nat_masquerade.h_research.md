# Research: sources/linux/include/net/netfilter/nf_nat_masquerade.h

## Purpose
Declares IPv4 and IPv6 masquerade NAT helpers and notifier registration for address/device changes that affect masqueraded connections.

## Important APIs/Data Structures
`nf_nat_masquerade_ipv4()` translates packets at a hook using an output device and NAT range. `nf_nat_masquerade_ipv6()` does the IPv6 equivalent. `nf_nat_masquerade_inet_register_notifiers()` and `_unregister_notifiers()` manage shared inet notifiers.

## Control Flow
Masquerade rules call the family helper with the current packet, range, and outgoing device. Notifiers track address or device changes so stale masqueraded conntracks can be invalidated or refreshed outside the packet path.

## Dependencies
Depends on sk_buffs, `struct nf_nat_range2`, net devices, and the main NAT interface.

## Integration Points
Used by nftables/iptables masquerade expressions and by `nf_nat_oif_changed()` through the stored masquerade interface index.

## Risks
Masquerade depends on the current outgoing device address, so route or address changes can make existing translations stale. Notifier registration must be global and balanced to avoid missing cleanup or keeping callbacks after module unload.

## Test/Build Signals
Build signals require `CONFIG_NF_NAT_MASQUERADE`. Runtime signals include correct source address selection, conntrack cleanup after device/address events, and paired notifier registration/unregistration.
