# Research: sources/linux/include/uapi/linux/netfilter/nf_conntrack_common.h

## Purpose
This header defines common conntrack states, status bits, event bits, timeout selectors, and expectation event identifiers shared by conntrack users. The leading source comment describes: Connection state tracking for netfilter. This is separated from, but required by, the NAT layer; it can also be used by an iptables extension..

## Important APIs/Data Structures
Named enums include `ip_conntrack_info`, `ip_conntrack_status`, `ip_conntrack_events`, `ip_conntrack_expect_events`. The header exports 6 object-like macros and 1 function-like helper macros; dominant macro families are `NF_CT` (6). Representative macros: `NF_CT_STATE_INVALID_BIT` = `(1 << 0)`, `NF_CT_STATE_BIT(ctinfo)` = `(1 << ((ctinfo) % IP_CT_IS_REPLY + 1))`, `NF_CT_STATE_UNTRACKED_BIT` = `(1 << 6)`, `NF_CT_EXPECT_PERMANENT` = `0x1`, `NF_CT_EXPECT_INACTIVE` = `0x2`, `NF_CT_EXPECT_USERSPACE` = `0x4`, `NF_CT_EXPECT_MASK` = `(NF_CT_EXPECT_PERMANENT | NF_CT_EXPECT_INACTI...`. Function-like helpers include `NF_CT_STATE_BIT(ctinfo)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_conntrack_common.h_research.md`; no checklist state is modified.
