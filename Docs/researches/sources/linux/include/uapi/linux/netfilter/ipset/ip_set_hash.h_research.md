# Research: sources/linux/include/uapi/linux/netfilter/ipset/ip_set_hash.h

## Purpose
This header defines hash ipset attribute compatibility aliases and flags for hash-based set variants. The leading source comment describes: Hash type specific error codes.

## Important APIs/Data Structures
Anonymous enum constants include `IPSET_ERR_HASH_FULL`, `IPSET_ERR_HASH_ELEM`, `IPSET_ERR_INVALID_PROTO`, `IPSET_ERR_MISSING_PROTO`, `IPSET_ERR_HASH_RANGE_UNSUPPORTED`, `IPSET_ERR_HASH_RANGE`. The header exports 0 object-like macros and 0 function-like helper macros; dominant macro families are none.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/netfilter/ipset/ip_set.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/ipset/ip_set_hash.h_research.md`; no checklist state is modified.
