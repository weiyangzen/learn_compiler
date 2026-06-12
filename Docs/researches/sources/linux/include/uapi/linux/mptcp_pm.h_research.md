# Research: sources/linux/include/uapi/linux/mptcp_pm.h

## Purpose
This header defines the generic-netlink path-manager event, command, endpoint, address, subflow, and attribute ABI for Multipath TCP. The leading source comment describes: Do not edit directly, auto-generated from:.

## Important APIs/Data Structures
Named enums include `mptcp_event_type`, `mptcp_event_attr`. Netlink/family identifiers include `MPTCP_PM_NAME` "mptcp_pm". The header exports 8 object-like macros and 0 function-like helper macros; dominant macro families are `MPTCP_PM` (6), `MPTCP_ATTR` (1), `MPTCP_SUBFLOW` (1). Representative macros: `MPTCP_PM_NAME` = `"mptcp_pm"`, `MPTCP_PM_VER` = `1`, `MPTCP_PM_ADDR_ATTR_MAX` = `(__MPTCP_PM_ADDR_ATTR_MAX - 1)`, `MPTCP_SUBFLOW_ATTR_MAX` = `(__MPTCP_SUBFLOW_ATTR_MAX - 1)`, `MPTCP_PM_ENDPOINT_MAX` = `(__MPTCP_PM_ENDPOINT_MAX - 1)`, `MPTCP_PM_ATTR_MAX` = `(__MPTCP_ATTR_AFTER_LAST - 1)`, `MPTCP_ATTR_MAX` = `(__MPTCP_ATTR_MAX - 1)`, `MPTCP_PM_CMD_MAX` = `(__MPTCP_PM_CMD_AFTER_LAST - 1)`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It has no explicit include dependencies beyond its include guard. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mptcp_pm.h_research.md`; no checklist state is modified.
