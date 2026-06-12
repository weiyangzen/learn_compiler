# Research: sources/linux/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h

## Purpose
This header defines protocol-number aliases used in conntrack tuple descriptions. The leading source comment describes: IP_CT_IS_REPLY.

## Important APIs/Data Structures
Named enums include `ip_conntrack_dir`. The header exports 0 object-like macros and 1 function-like helper macros; dominant macro families are none. Representative macros: `CTINFO2DIR(ctinfo)` = `((ctinfo) >= IP_CT_IS_REPLY ? IP_CT_DIR_REPLY...`. Function-like helpers include `CTINFO2DIR(ctinfo)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/netfilter.h>`, `<linux/netfilter/nf_conntrack_common.h> /* IP_CT_IS_REPLY */`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_conntrack_tuple_common.h_research.md`; no checklist state is modified.
