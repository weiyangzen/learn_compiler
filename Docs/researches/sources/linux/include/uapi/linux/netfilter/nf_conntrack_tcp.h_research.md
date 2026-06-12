# Research: sources/linux/include/uapi/linux/netfilter/nf_conntrack_tcp.h

## Purpose
This header defines TCP conntrack state identifiers, timeout indexes, and flag masks used by conntrack timeout and state UAPI. The leading source comment describes: TCP tracking..

## Important APIs/Data Structures
Exported structs include `nf_ct_tcp_flags`. Named enums include `tcp_conntrack`. The header exports 9 object-like macros and 0 function-like helper macros; dominant macro families are `IP_CT` (8), `TCP_CONNTRACK` (1). Representative macros: `TCP_CONNTRACK_SYN_SENT2` = `TCP_CONNTRACK_LISTEN`, `IP_CT_TCP_FLAG_WINDOW_SCALE` = `0x01`, `IP_CT_TCP_FLAG_SACK_PERM` = `0x02`, `IP_CT_TCP_FLAG_CLOSE_INIT` = `0x04`, `IP_CT_TCP_FLAG_BE_LIBERAL` = `0x08`, `IP_CT_TCP_FLAG_DATA_UNACKNOWLEDGED` = `0x10`, `IP_CT_TCP_FLAG_MAXACK_SET` = `0x20`, `IP_CT_EXP_CHALLENGE_ACK` = `0x40`, `IP_CT_TCP_SIMULTANEOUS_OPEN` = `0x80`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_conntrack_tcp.h_research.md`; no checklist state is modified.
