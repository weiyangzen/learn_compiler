# Research: sources/linux/net/mac802154/mib.c

## Purpose
`mib.c` implements MAC information base helpers, primarily serializing netdevice-level access to LLSEC state and applying channel/page changes.

## Important APIs/Data Structures
- `mac802154_dev_set_page_channel()` wraps the driver channel setter and updates PHY current channel/page on success.
- LLSEC wrappers include parameter get/set, key add/delete, device add/delete, device-key add/delete, security-level add/delete, and table lock/get/unlock.
- All LLSEC wrappers use `struct ieee802154_sub_if_data` and its `sec` and `sec_mtx` fields.

## Control Flow
- Channel changes assert RTNL, require an IEEE 802.15.4 netdev type, invoke `drv_set_channel()`, then update cached PHY channel/page only on success.
- Each LLSEC operation validates the netdev type with `BUG_ON()`, locks `sdata->sec_mtx`, calls the matching `mac802154_llsec_*()` function, and unlocks.
- Table inspection is split into explicit lock, get table pointer, and unlock calls.

## Dependencies
- Includes mac802154, IEEE 802.15.4 netdev, cfg802154, internal state, and driver ops.
- Depends on `llsec.c` for actual security table and cryptographic behavior.

## Integration Points
- Used by `mac_cmd.c` through `ieee802154_llsec_ops`.
- Called by MLME/start paths to set LLSEC PAN/coordinator data.
- Directly coordinates with driver channel operations.

## Risks
- `BUG_ON(dev->type != ARPHRD_IEEE802154)` makes misuse fatal rather than recoverable.
- `mac802154_dev_set_page_channel()` only logs driver failure, so callers do not receive a status.
- Exposing the LLSEC table pointer requires callers to honor the explicit lock/unlock protocol.

## Test/Build Signals
- Build signals come from matching LLSEC and driver-op prototypes.
- No local tests; correctness is observed through cfg802154 management operations and secure RX/TX.
