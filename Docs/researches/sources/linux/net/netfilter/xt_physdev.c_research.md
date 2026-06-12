# Research: sources/linux/net/netfilter/xt_physdev.c

## Purpose
`xt_physdev.c` implements the `physdev` match for bridged packets, allowing rules to match physical bridge input/output devices and bridge traversal state.

## Important APIs/data structures
The match consumes `struct xt_physdev_info`, including device names, masks, flags, and inversion flags. `physdev_mt()` reads bridge netfilter metadata. Check helpers validate hook compatibility and device-name string termination.

## Control flow
Rule insertion validates bridge-specific predicates against hook masks and checks name bounds. Packet matching evaluates bridged, inbound, outbound, physical input name, and physical output name predicates, applying masks and inversion.

## Dependencies
Dependencies include x_tables, bridge netfilter skb metadata, netdevice names, and IPv4/IPv6 registration.

## Integration points
Aliases `ipt_physdev` and `ip6t_physdev` expose the match. It carries bridge-layer context into iptables rules.

## Risks
The match depends on bridge netfilter being active and metadata attached. Hook misuse or missing bridge context changes behavior. Device name masks and termination checks are important for safety.

## Test/build signals
Build requires bridge netfilter integration and xtables. Tests should cover bridged/non-bridged packets, phys-in/phys-out names and masks, inversion, hook validation, string bound checks, and IPv4/IPv6 aliases.
