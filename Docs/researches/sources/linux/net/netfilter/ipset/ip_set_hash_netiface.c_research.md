# Research: sources/linux/net/netfilter/ipset/ip_set_hash_netiface.c

## Purpose
This file implements `hash:net,iface`, an ipset type that combines an IP network prefix with an interface name. It supports normal interfaces, bridge physical devices, interface wildcard matching, `nomatch`, and `/0` prefixes.

## Important APIs/Data Structures
The IPv4 and IPv6 element structs include address, `physdev`, `cidr`, `nomatch`, `elem`, `wildcard`, and `char iface[IFNAMSIZ]`. Hashed companion structs exclude the full interface string via `HKEY_DATALEN`, while full elements are compared with `strcmp` or wildcard `strncmp`. The file enables `IP_SET_HASH_WITH_NETS`, `IP_SET_HASH_WITH_MULTI`, and `IP_SET_HASH_WITH_NET0`.

## Control Flow
Packet-path `kadt` masks the packet IP using the current prefix length, selects input/output interface based on dimension flags, optionally reads bridge physical device names when `CONFIG_BRIDGE_NETFILTER` and `IPSET_FLAG_PHYSDEV` are active, rejects empty names, and dispatches. Userspace `uadt` validates `IP`, `IFACE`, flags, optional CIDR/range, and extensions. IPv4 supports range expansion into CIDR blocks; IPv6 accepts only a single masked prefix. Tests and singleton operations return through `ip_set_enomatch` and duplicate handling.

## Dependencies
Dependencies include ipset core, `pfxlen.h`, bridge netfilter helpers guarded by `CONFIG_BRIDGE_NETFILTER`, netlink string helpers, IPv4/IPv6 masking, and generated hash code.

## Integration Points
The type registers `IPSET_TYPE_IP | IPSET_TYPE_IFACE | IPSET_TYPE_NOMATCH` and dimension two. It integrates with packet metadata from `xt_action_param` (`par->state->in/out`) and optional bridge physical-device metadata.

## Risks
Wildcard comparison uses the stored interface string length, so empty names are rejected but broad prefixes can match many devices. Bridge physical device matching silently depends on build configuration and skb bridge metadata. The generated multi-match path relies on `++*multi` in equality, so changes to comparison semantics can affect lookup iteration.

## Test/Build Signals
Build with and without `CONFIG_BRIDGE_NETFILTER`. Test exact and wildcard interface names, input/output dimensions, `PHYSDEV`, `/0`, IPv4 range expansion, IPv6 prefix matching, `nomatch`, list output flags, and rejection of missing or empty interface attributes.
