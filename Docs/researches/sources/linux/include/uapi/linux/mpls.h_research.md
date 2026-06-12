# Research: sources/linux/include/uapi/linux/mpls.h

## Purpose
This header defines MPLS label-stack encoding constants, special labels, TTL/TC/BOS helpers, and rtnetlink attribute identifiers. The leading source comment describes: Reference: RFC 5462, RFC 3032 0 1 2 3 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ | Label | TC |S| TTL | +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+.

## Important APIs/Data Structures
Exported structs include `mpls_label`, `mpls_link_stats`. Anonymous enum constants include `MPLS_STATS_UNSPEC`, `MPLS_STATS_LINK`. The header exports 18 object-like macros and 0 function-like helper macros; dominant macro families are `MPLS_LABEL` (9), `MPLS_LS` (8), `MPLS_STATS` (1). Representative macros: `MPLS_LS_LABEL_MASK` = `0xFFFFF000`, `MPLS_LS_LABEL_SHIFT` = `12`, `MPLS_LS_TC_MASK` = `0x00000E00`, `MPLS_LS_TC_SHIFT` = `9`, `MPLS_LS_S_MASK` = `0x00000100`, `MPLS_LS_S_SHIFT` = `8`, `MPLS_LS_TTL_MASK` = `0x000000FF`, `MPLS_LS_TTL_SHIFT` = `0`, `MPLS_LABEL_IPV4NULL` = `0`, `MPLS_LABEL_RTALERT` = `1`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<asm/byteorder.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mpls.h_research.md`; no checklist state is modified.
