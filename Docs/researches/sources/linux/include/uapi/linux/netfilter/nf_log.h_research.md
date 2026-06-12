# Research: sources/linux/include/uapi/linux/netfilter/nf_log.h

## Purpose
This header defines netfilter logging family constants and logger selection types. The leading source comment describes: Log TCP sequence numbers.

## Important APIs/Data Structures
The header exports 8 object-like macros and 0 function-like helper macros; dominant macro families are `NF_LOG` (8). Representative macros: `NF_LOG_TCPSEQ` = `0x01`, `NF_LOG_TCPOPT` = `0x02`, `NF_LOG_IPOPT` = `0x04`, `NF_LOG_UID` = `0x08`, `NF_LOG_NFLOG` = `0x10`, `NF_LOG_MACDECODE` = `0x20`, `NF_LOG_MASK` = `0x2f`, `NF_LOG_PREFIXLEN` = `128`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include iptables/nftables/ipset/conntrack tools and kernel netfilter modules that share command, verdict, state, and attribute encodings. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netfilter state/verdict values are shared by several user tools and kernel modules; overlapping namespaces and revision constants need careful preservation. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netfilter/nf_log.h_research.md`; no checklist state is modified.
