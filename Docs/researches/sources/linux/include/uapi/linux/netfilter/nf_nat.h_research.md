# Research: sources/linux/include/uapi/linux/netfilter/nf_nat.h

## Purpose
This header defines NAT range flags, range structures, and protocol-specific min/max address or port fields shared by NAT users. The leading source comment describes: _NETFILTER_NF_NAT_H.

## Important APIs/Data Structures
Exported structs include `nf_nat_ipv4_range`, `nf_nat_ipv4_multi_range_compat`, `nf_nat_range`, `nf_nat_range2`. The header exports 9 object-like macros and 0 function-like helper macros; dominant macro families are `NF_NAT` (9). Representative macros: `NF_NAT_RANGE_MAP_IPS` = `(1 << 0)`, `NF_NAT_RANGE_PROTO_SPECIFIED` = `(1 << 1)`, `NF_NAT_RANGE_PROTO_RANDOM` = `(1 << 2)`, `NF_NAT_RANGE_PERSISTENT` = `(1 << 3)`, `NF_NAT_RANGE_PROTO_RANDOM_FULLY` = `(1 << 4)`, `NF_NAT_RANGE_PROTO_OFFSET` = `(1 << 5)`, `NF_NAT_RANGE_NETMAP` = `(1 << 6)`, `NF_NAT_RANGE_PROTO_RANDOM_ALL` = `\`, `NF_NAT_RANGE_MASK` = `\`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/netfilter.h>`, `<linux/netfilter/nf_conntrack_tuple_common.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_nat.h_research.md`; no checklist state is modified.
