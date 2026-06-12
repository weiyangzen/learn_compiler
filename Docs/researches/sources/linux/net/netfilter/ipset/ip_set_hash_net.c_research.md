# Research: sources/linux/net/netfilter/ipset/ip_set_hash_net.c

## Purpose
This file implements `hash:net`, an ipset type for IPv4 and IPv6 network prefixes. It supports `nomatch` entries and IPv4 range input converted to CIDR chunks.

## Important APIs/Data Structures
`struct hash_net4_elem` stores `__be32 ip`, `u8 nomatch`, and `u8 cidr`; `struct hash_net6_elem` stores `union nf_inet_addr ip` with the same metadata. `data_netmask` applies prefix masks, `do_data_match` returns `-ENOTEMPTY` for nomatch entries, and list callbacks emit `IP`, `CIDR`, and optional `CADT_FLAGS`. `hash_net_type` registers `IPSET_TYPE_IP | IPSET_TYPE_NOMATCH`, dimension one.

## Control Flow
Packet-path `kadt` initializes the current lookup CIDR from the generated nets table, rejects CIDR zero in normal lookup, uses host mask for tests, masks the packet address, and dispatches. Userspace `uadt` parses `IP`, optional `CIDR`, optional `IP_TO`, flags, and extensions. IPv4 singleton/test operations mask and dispatch immediately; IPv4 range additions convert the range into CIDR blocks with `ip_set_range_to_cidr`, using `h->next.ip` on retry. IPv6 rejects `IP_TO` and masks a single prefix.

## Dependencies
The code depends on ipset core, `pfxlen.h`, netlink helpers, IPv4/IPv6 address helpers, `ip_set_hash.h`, and generated net-aware hash logic.

## Integration Points
`hash:net` is registered for unspecified family and integrates with ipset userspace create/add/test/list operations. Generated code uses `IP_SET_HASH_WITH_NETS` to maintain prefix-length lookup metadata used in packet matching.

## Risks
CIDR zero is invalid for this type; other net types in this group may allow `/0`, so behavior differs. The `nomatch` flag alters test semantics and must be stored outside equality comparisons. Full IPv4 ranges can overflow the range checks and return `IPSET_ERR_HASH_RANGE` or `-ERANGE`.

## Test/Build Signals
Build the module and verify registration. Test IPv4/IPv6 prefix add/test/delete, IPv4 range-to-CIDR expansion, `nomatch`, invalid CIDR zero and over-host-mask values, extension listing, and retry behavior for ranges larger than `IPSET_MAX_RANGE`.
