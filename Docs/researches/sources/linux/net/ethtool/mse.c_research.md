# Research: sources/linux/net/ethtool/mse.c

## Purpose
`mse.c` implements the ethtool netlink MSE GET command for PHY mean square error reporting. It reports MSE capabilities and one or more channel snapshots from a PHY driver.

## Important APIs/Data Structures
- `PHY_MSE_CHANNEL_COUNT` reserves storage for channels A through D; worst-channel and link-wide modes are mutually exclusive alternatives.
- `struct mse_reply_data` stores `struct phy_mse_capability`, a dynamically allocated snapshot array, and snapshot count.
- `struct mse_snapshot_entry` pairs `struct phy_mse_snapshot` with a channel enum.
- `get_snapshot_if_supported()` and `mse_get_channels()` implement channel selection priority.
- `mse_channel_to_attr()` maps PHY channel identifiers to netlink attributes.
- `ethnl_mse_request_ops` registers the GET command with cleanup for allocated snapshots.

## Control Flow
The prepare callback resolves a target PHY, begins ethtool ops, locks the PHY, requires `get_mse_capability` and `get_mse_snapshot`, rejects link-down PHYs, reads capabilities, and gathers snapshots. Snapshot collection first tries individual A-D channels, then worst-channel if no individual channels are available, then link-wide if neither individual nor worst is supported. Cleanup frees the snapshot array.

Reply sizing emits a capabilities nest and per-snapshot channel nests. Fields are conditional on capability bits: average MSE, peak MSE, worst peak MSE, refresh rate, and number of symbols. Fill mirrors that layout and cancels the current nest on attribute insertion failure.

## Dependencies
The file depends on PHY core MSE structures and callbacks, shared ethtool netlink request handling, `ethnl_req_get_phydev()`, PHY locking, and `nla_put_uint()` helpers.

## Integration Points
`netlink.c` registers MSE as a per-PHY GET command using `ethnl_perphy_start`, `ethnl_perphy_dumpit`, and `ethnl_perphy_done`. It shares PHY selection and dump behavior with PHY, PLCA, and PSE-style commands.

## Risks
Capability bits determine both allocation use and reply contents, so inconsistent driver capability reporting can cause missing or misleading fields. `mse_get_channels()` allocates room for four snapshots even when only worst or link-wide is used, which is safe but assumes individual channel count remains four. Link-down returns `-ENETDOWN`, so userspace must distinguish unavailable data from unsupported operation.

## Test/Build Signals
Tests should cover no PHY, unsupported callbacks, link down, no capabilities, individual channel snapshots, worst-channel fallback, link-wide fallback, and nest failure cleanup. Build signals include request ops registration and availability of PHY MSE constants.
