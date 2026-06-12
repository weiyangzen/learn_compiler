# Research: sources/linux/include/uapi/linux/netconf.h

## Purpose
This header defines rtnetlink netconf message types and attributes for per-family/per-device network configuration reporting. The leading source comment describes: _UAPI_LINUX_NETCONF_H_.

## Important APIs/Data Structures
Exported structs include `netconfmsg`. Anonymous enum constants include `NETCONFA_UNSPEC`, `NETCONFA_IFINDEX`, `NETCONFA_FORWARDING`, `NETCONFA_RP_FILTER`, `NETCONFA_MC_FORWARDING`, `NETCONFA_PROXY_NEIGH`, `NETCONFA_IGNORE_ROUTES_WITH_LINKDOWN`, `NETCONFA_INPUT`, `NETCONFA_BC_FORWARDING`, `NETCONFA_FORCE_FORWARDING`. The header exports 4 object-like macros and 0 function-like helper macros; dominant macro families are `NETCONFA_IFINDEX` (2), `NETCONFA_ALL` (1), `NETCONFA_MAX` (1). Representative macros: `NETCONFA_MAX` = `(__NETCONFA_MAX - 1)`, `NETCONFA_ALL` = `-1`, `NETCONFA_IFINDEX_ALL` = `-1`, `NETCONFA_IFINDEX_DEFAULT` = `-2`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/netlink.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/netconf.h_research.md`; no checklist state is modified.
