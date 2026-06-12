# Research: sources/linux/include/uapi/linux/mptcp.h

## Purpose
This header defines MPTCP socket option structures and constants for path-manager address management and subflow endpoint information. The leading source comment describes: for sockaddr_in and sockaddr_in6.

## Important APIs/Data Structures
Exported structs include `mptcp_info`, `mptcp_subflow_data`, `mptcp_subflow_addrs`, `mptcp_subflow_info`, `mptcp_full_info`. Netlink/family identifiers include `MPTCP_PM_CMD_GRP_NAME` "mptcp_pm_cmds", `MPTCP_PM_EV_GRP_NAME` "mptcp_pm_events". The header exports 38 object-like macros and 0 function-like helper macros; dominant macro families are `MPTCP_PM` (11), `MPTCP_SUBFLOW` (10), `MPTCP_RST` (7), `MPTCP_INFO` (3), `mptcpi_endp` (2), `mptcpi_limit` (2), `MPTCP_FULL` (1), `MPTCP_TCPINFO` (1). Representative macros: `MPTCP_SUBFLOW_FLAG_MCAP_REM` = `_BITUL(0)`, `MPTCP_SUBFLOW_FLAG_MCAP_LOC` = `_BITUL(1)`, `MPTCP_SUBFLOW_FLAG_JOIN_REM` = `_BITUL(2)`, `MPTCP_SUBFLOW_FLAG_JOIN_LOC` = `_BITUL(3)`, `MPTCP_SUBFLOW_FLAG_BKUP_REM` = `_BITUL(4)`, `MPTCP_SUBFLOW_FLAG_BKUP_LOC` = `_BITUL(5)`, `MPTCP_SUBFLOW_FLAG_FULLY_ESTABLISHED` = `_BITUL(6)`, `MPTCP_SUBFLOW_FLAG_CONNECTED` = `_BITUL(7)`, `MPTCP_SUBFLOW_FLAG_MAPVALID` = `_BITUL(8)`, `MPTCP_PM_CMD_GRP_NAME` = `"mptcp_pm_cmds"`, plus 2 more.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<netinet/in.h>		/* for sockaddr_in and sockaddr_in6	*/`, `<sys/socket.h>		/* for struct sockaddr			*/`, `<linux/const.h>`, `<linux/types.h>`, `<linux/in.h>		/* for sockaddr_in			*/`, `<linux/in6.h>		/* for sockaddr_in6			*/`, `<linux/socket.h>	/* for sockaddr_storage and sa_family	*/`, `<linux/mptcp_pm.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/mptcp.h_research.md`; no checklist state is modified.
