# Research: sources/linux/include/uapi/linux/mroute6.h

## Purpose
This header defines IPv6 multicast routing socket options, virtual-interface structures, multicast forwarding cache messages, counters, and PIM/assert controls. The leading source comment describes: For struct sockaddr_in6..

## Important APIs/Data Structures
Exported structs include `mif6ctl`, `mf6cctl`, `sioc_sg_req6`, `sioc_mif_req6`, `mrt6msg`. Anonymous enum constants include `IP6MRA_CREPORT_UNSPEC`, `IP6MRA_CREPORT_MSGTYPE`, `IP6MRA_CREPORT_MIF_ID`, `IP6MRA_CREPORT_SRC_ADDR`, `IP6MRA_CREPORT_DST_ADDR`, `IP6MRA_CREPORT_PKT`. The header exports 32 object-like macros and 5 function-like helper macros; dominant macro families are `MRT6_FLUSH` (5), `MRT6_ADD` (3), `MRT6_DEL` (3), `ALL_MIFS` (1), `IF_SETSIZE` (1), `IP6MRA_CREPORT` (1), `MAXMIFS` (1), `MIFF_REGISTER` (1). Representative macros: `MRT6_BASE` = `200`, `MRT6_INIT` = `(MRT6_BASE)`, `MRT6_DONE` = `(MRT6_BASE+1)`, `MRT6_ADD_MIF` = `(MRT6_BASE+2)`, `MRT6_DEL_MIF` = `(MRT6_BASE+3)`, `MRT6_ADD_MFC` = `(MRT6_BASE+4)`, `MRT6_DEL_MFC` = `(MRT6_BASE+5)`, `MRT6_VERSION` = `(MRT6_BASE+6)`, `MRT6_ASSERT` = `(MRT6_BASE+7)`, `MRT6_PIM` = `(MRT6_BASE+8)`, plus 2 more. Function-like helpers include `IF_SET(n, p)`, `IF_CLR(n, p)`, `IF_ISSET(n, p)`, `IF_COPY(f, t)`, `IF_ZERO(p)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/const.h>`, `<linux/types.h>`, `<linux/sockios.h>`, `<linux/in6.h>		/* For struct sockaddr_in6. */`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mroute6.h_research.md`; no checklist state is modified.
