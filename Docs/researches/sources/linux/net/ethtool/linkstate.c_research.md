# Research: sources/linux/net/ethtool/linkstate.c

## Purpose
`linkstate.c` implements the LINKSTATE netlink GET command. It reports current carrier state, optional PHY signal quality index values, optional extended link state/substate, and optional link down event statistics.

## Important APIs/Data Structures
- `struct linkstate_reply_data` stores link status, SQI/SQI max, `struct ethtool_link_ext_stats`, and `struct ethtool_link_ext_state_info`.
- `linkstate_get_sqi()` and `linkstate_get_sqi_max()` call PHY driver hooks while holding `phydev->lock`.
- `linkstate_sqi_critical_error()` treats unsupported or link-down SQI as non-fatal, but propagates other errors.
- `linkstate_get_link_ext_state()` calls `dev->ethtool_ops->get_link_ext_state()` and marks the result present.
- `ethnl_linkstate_get_policy` uses the stats-capable header policy.

## Control Flow
The prepare callback resolves the target PHY through `ethnl_req_get_phydev()`, begins ethtool ops, reads link state with `__ethtool_get_link()`, attempts SQI and SQI max, optionally fetches extended link state when the netdevice is up, initializes stats to `ETHTOOL_STAT_NOT_SET`, and gathers PHY and device extended stats only when `ETHTOOL_FLAG_STATS` is set. Reply construction includes only valid or provided fields.

## Dependencies
This file depends on PHY core APIs, `phylib_stubs.h`, shared ethtool stats initialization, `__ethtool_get_link()`, optional PHY driver SQI hooks, optional device `get_link_ext_state` and `get_link_ext_stats` hooks, and `phy_ethtool_get_link_ext_stats()`.

## Integration Points
`ethnl_linkstate_request_ops` is registered by `netlink.c` for LINKSTATE GET and dump handling. PHY selection is shared with other per-PHY netlink commands through `ethnl_req_get_phydev()`. Link-down event statistics can combine PHY-level and netdevice-level providers.

## Risks
SQI values are emitted only when both SQI and SQI max are non-negative and SQI is not greater than max, so partial driver support is silently omitted. Extended link state is queried only while the interface is up. Non-critical SQI errors are intentionally hidden, while unexpected PHY errors abort the whole request. Stats rely on callers setting `ETHTOOL_FLAG_STATS`.

## Test/Build Signals
Runtime tests should include devices with no PHY, PHY without SQI hooks, link down, invalid SQI/max ordering, extended state with and without substate, stats flag behavior, and propagation of true PHY driver errors. Build signals are references from `netlink.c` and availability of `struct ethtool_link_ext_state_info`.
