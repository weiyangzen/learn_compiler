# Research: sources/linux/net/ethtool/plca.c

## Purpose
`plca.c` implements ethtool netlink support for PLCA configuration and status on PHY devices. It supports GET configuration, SET configuration, and GET status.

## Important APIs/Data Structures
- `struct plca_reply_data` stores `struct phy_plca_cfg` and `struct phy_plca_status`.
- `plca_update_sint()` copies optional unsigned netlink attributes into signed integer config fields and marks modification.
- `ethnl_plca_get_cfg_policy`, `ethnl_plca_set_cfg_policy`, and `ethnl_plca_get_status_policy` define accepted attributes and ranges.
- `plca_get_cfg_prepare_data()` and `plca_get_status_prepare_data()` resolve the PHY, check global `ethtool_phy_ops`, and call PLCA PHY operations under `ethnl_ops_begin()`.
- `ethnl_set_plca()` builds a partial config initialized to all `-1` sentinel values and calls `set_plca_cfg()` only when at least one field was supplied.

## Control Flow
GET configuration resolves a PHY using the PHY-aware header, verifies `ethtool_phy_ops->get_plca_cfg`, initializes config bytes to `0xff` so signed fields default to `-1`, calls the PHY operation, and emits only fields whose signed value is non-negative. SET resolves a PHY, verifies `set_plca_cfg`, initializes all fields to sentinel `-1`, updates attributes present in the request, returns zero for no-op, and delegates validation/application to the PHY op. GET status similarly resolves a PHY and calls `get_plca_status`, then emits a boolean status.

## Dependencies
The file depends on PHY core, `ethtool_phy_ops`, ethtool netlink PHY header parsing, and PLCA structures in ethtool/PHY headers. It uses the generic netlink dispatcher for RTNL and netdev locking.

## Integration Points
`netlink.c` registers PLCA config GET as a per-PHY dump command, PLCA SET as a generic set command, and PLCA status GET as a per-PHY dump command. The notification command for config changes is `ETHTOOL_MSG_PLCA_NTF`.

## Risks
The partial-update sentinel convention relies on all signed fields treating negative values as unspecified. `plca_update_sint()` chooses decoding based on the set policy array, so policy changes must stay aligned with destination field types. Comments use C++ `//` style, which is accepted by the kernel compiler but differs from most local style.

## Test/Build Signals
Tests should cover GET with unsupported PHY ops, explicit PHY index, omitted fields with negative sentinels, SET no-op, each individual SET field, range-policy rejection, status reporting, and notification after config changes. Build signals include per-PHY command registration in `netlink.c`.
