# Research: sources/linux/include/uapi/linux/mroute.h

## Purpose
This header defines IPv4 multicast routing socket options, virtual-interface structures, multicast forwarding cache messages, counters, and PIM/assert controls. The leading source comment describes: For struct in_addr..

## Important APIs/Data Structures
Exported structs include `vifctl`, `mfcctl`, `sioc_sg_req`, `sioc_vif_req`, `igmpmsg`. Anonymous enum constants include `IPMRA_TABLE_UNSPEC`, `IPMRA_TABLE_ID`, `IPMRA_TABLE_CACHE_RES_QUEUE_LEN`, `IPMRA_TABLE_MROUTE_REG_VIF_NUM`, `IPMRA_TABLE_MROUTE_DO_ASSERT`, `IPMRA_TABLE_MROUTE_DO_PIM`, `IPMRA_TABLE_VIFS`, `IPMRA_TABLE_MROUTE_DO_WRVIFWHOLE`, `IPMRA_VIF_UNSPEC`, `IPMRA_VIF`, `IPMRA_VIFA_UNSPEC`, `IPMRA_VIFA_IFINDEX`, plus 16 more. The header exports 37 object-like macros and 6 function-like helper macros; dominant macro families are `MRT_FLUSH` (5), `MRT_ADD` (3), `MRT_DEL` (3), `ALL_VIFS` (1), `IGMPMSG_NOCACHE` (1), `IGMPMSG_WHOLEPKT` (1), `IGMPMSG_WRONGVIF` (1), `IGMPMSG_WRVIFWHOLE` (1). Representative macros: `MRT_BASE` = `200`, `MRT_INIT` = `(MRT_BASE)`, `MRT_DONE` = `(MRT_BASE+1)`, `MRT_ADD_VIF` = `(MRT_BASE+2)`, `MRT_DEL_VIF` = `(MRT_BASE+3)`, `MRT_ADD_MFC` = `(MRT_BASE+4)`, `MRT_DEL_MFC` = `(MRT_BASE+5)`, `MRT_VERSION` = `(MRT_BASE+6)`, `MRT_ASSERT` = `(MRT_BASE+7)`, `MRT_PIM` = `(MRT_BASE+8)`, plus 2 more. Function-like helpers include `VIFM_SET(n,m)`, `VIFM_CLR(n,m)`, `VIFM_ISSET(n,m)`, `VIFM_CLRALL(m)`, `VIFM_COPY(mfrom,mto)`, `VIFM_SAME(m1,m2)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/sockios.h>`, `<linux/types.h>`, `<linux/in.h>		/* For struct in_addr. */`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mroute.h_research.md`; no checklist state is modified.
