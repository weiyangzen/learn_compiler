# Research: sources/linux/include/uapi/linux/neighbour.h

## Purpose
This header defines neighbour table rtnetlink message structures, flags, states, attributes, cacheinfo, and proxy-table controls. The leading source comment describes: Originator of entry.

## Important APIs/Data Structures
Exported structs include `ndmsg`, `nda_cacheinfo`, `ndt_stats`, `ndtmsg`, `ndt_config`. Anonymous enum constants include `NDA_UNSPEC`, `NDA_DST`, `NDA_LLADDR`, `NDA_CACHEINFO`, `NDA_PROBES`, `NDA_VLAN`, `NDA_PORT`, `NDA_VNI`, `NDA_IFINDEX`, `NDA_MASTER`, `NDA_LINK_NETNSID`, `NDA_SRC_VNI`, plus 41 more. The header exports 24 object-like macros and 0 function-like helper macros; dominant macro families are `NTF_EXT` (4), `NDA_MAX` (1), `NDTA_MAX` (1), `NDTPA_MAX` (1), `NFEA_MAX` (1), `NTF_MASTER` (1), `NTF_OFFLOADED` (1), `NTF_PROXY` (1). Representative macros: `NDA_MAX` = `(__NDA_MAX - 1)`, `NTF_USE` = `(1 << 0)`, `NTF_SELF` = `(1 << 1)`, `NTF_MASTER` = `(1 << 2)`, `NTF_PROXY` = `(1 << 3)`, `NTF_EXT_LEARNED` = `(1 << 4)`, `NTF_OFFLOADED` = `(1 << 5)`, `NTF_STICKY` = `(1 << 6)`, `NTF_ROUTER` = `(1 << 7)`, `NTF_EXT_MANAGED` = `(1 << 0)`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/netlink.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/neighbour.h_research.md`; no checklist state is modified.
