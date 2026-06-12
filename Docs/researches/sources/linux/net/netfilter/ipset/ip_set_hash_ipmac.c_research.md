# Research: sources/linux/net/netfilter/ipset/ip_set_hash_ipmac.c

## Purpose
This module implements the `hash:ip,mac` ipset type for IPv4/IPv6 address plus Ethernet MAC address pairs. It uses the generic hash template for storage and supplies MAC-aware element parsing and packet extraction.

## Important APIs/Data Structures
- `struct hash_ipmac4_elem` stores an IPv4 address and aligned Ethernet address storage.
- `struct hash_ipmac6_elem` stores an IPv6 address and aligned Ethernet address storage.
- Equality helpers compare both IP and MAC, and list helpers emit both `IPSET_ATTR_IP` and `IPSET_ATTR_ETHER`.
- `hash_ipmac_type` registers the type with revision range 0..1 and bucket-size/initval support at max revision.

## Control Flow
The file defines IPv4 element helpers, includes the hash generator, implements IPv4 kernel/userspace ADT, then repeats for IPv6 and emits the shared create function. Kernel ADT requires a valid Ethernet skb with a set MAC header, extracts source or destination MAC based on dimension flags, rejects zero MACs, extracts source/destination IP, and dispatches. Userspace ADT requires both `IP` and `ETHER`, validates extension attributes, rejects zero MACs, and dispatches one element.

## Dependencies
The module depends on Ethernet helpers and constants, IPv4/IPv6 address helpers, jhash/random via the generator, netlink attribute parsing, ipset core helpers, and `ip_set_hash_gen.h`.

## Integration Points
It is selected by `CONFIG_IP_SET_HASH_IPMAC` and registers with the ipset core as `hash:ip,mac`, feature flags `IPSET_TYPE_IP | IPSET_TYPE_MAC`, dimension two, family unspecified. Xtables set match/target paths can use packet-side `kadt`; userspace `ipset(8)` uses netlink `uadt`.

## Risks
Packet-side matching only works for Ethernet devices with valid MAC headers. Unlike `bitmap:ip,mac`, this type does not represent incomplete IP-only entries; userspace must provide a MAC. MAC zero rejection is required to avoid ambiguous elements. Element structs are padded/aligned for jhash; changes to layout must preserve `HKEY_DATALEN` divisibility by `sizeof(u32)`.

## Test/Build Signals
Build with `CONFIG_IP_SET_HASH_IPMAC` and IPv6 enabled. Test IPv4 and IPv6 create/add/delete/test/list, packet matching for source and destination MAC selection, zero MAC rejection, missing/truncated `ETHER` netlink attributes, timeout/extension behavior, bucket resize, and module registration/unregistration.
