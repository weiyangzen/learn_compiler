# Research: sources/linux/include/uapi/linux/net_dropmon.h

## Purpose
This header defines drop-monitor generic-netlink commands, attributes, alert modes, origin selectors, and packet/trace metadata structures. The leading source comment describes: These are the netlink message types for this protocol.

## Important APIs/Data Structures
Exported structs include `net_dm_drop_point`, `net_dm_config_entry`, `net_dm_config_msg`, `net_dm_alert_msg`, `net_dm_user_msg`. Named enums include `net_dm_attr`, `net_dm_alert_mode`, `net_dm_origin`. The header exports 6 object-like macros and 0 function-like helper macros; dominant macro families are `NET_DM` (6). Representative macros: `NET_DM_CFG_VERSION` = `0`, `NET_DM_CFG_ALERT_COUNT` = `1`, `NET_DM_CFG_ALERT_DELAY` = `2`, `NET_DM_CFG_MAX` = `3`, `NET_DM_CMD_MAX` = `(_NET_DM_CMD_MAX - 1)`, `NET_DM_GRP_ALERT` = `1`.

## Control Flow
There is no local executable control flow. Runtime behavior is driven by user space selecting commands, attributes, flags, states, or verdicts from this header and serializing them into socket options, rtnetlink, generic-netlink, or netfilter messages handled elsewhere.

## Dependencies
It includes `<linux/types.h>`, `<linux/netlink.h>`. Its semantic dependencies are the kernel subsystem and user-space tooling that agree on the exact numeric constants, struct sizes, and reserved-field rules declared here.

## Integration Points
Integration points include rtnetlink, generic netlink, socket options, networking tools, and kernel protocol modules that serialize these attributes across the user/kernel ABI. For compiler or binding research, this file should be treated as a user/kernel ABI contract: names are documentation, but numeric values, field order, alignment, and ioctl/netlink encodings are the compatibility surface.

## Risks
Netlink enum numbering is append-only in practice; changing attribute IDs, policy expectations, or multicast group names can break iproute2 and other tools. Reserved fields and flags should remain zeroed or feature-gated as documented by the owning subsystem, and translators should preserve aliases rather than deduplicating them blindly.

## Test/Build Signals
Header-level build signals are successful preprocessing and compilation of C files that include this UAPI header with `__u*`/`__s*` types resolved by its includes. Practical signals include networking selftests or tool builds that exercise these constants through netlink/socket APIs, plus kernel builds of the matching protocol module. This work item's report artifact is `Docs/researches/sources/linux/include/uapi/linux/net_dropmon.h_research.md`; no checklist state is modified.
