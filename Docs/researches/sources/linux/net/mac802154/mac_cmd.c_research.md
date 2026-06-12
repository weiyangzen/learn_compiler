# Research: sources/linux/net/mac802154/mac_cmd.c

## Purpose
`mac_cmd.c` wires mac802154 MLME/MAC-management operations into cfg802154-facing callbacks, including PAN start, MAC parameter get/set, and LLSEC operation dispatch.

## Important APIs/Data Structures
- `mac802154_mlme_start_req()` initializes PAN/channel identity and LLSEC coordinator parameters.
- `mac802154_set_mac_params()` and `mac802154_get_mac_params()` synchronize user-visible MAC/PHY settings with `wpan_dev` and driver callbacks.
- `mac802154_llsec_ops` maps cfg802154 LLSEC operations onto MIB wrapper functions.
- `mac802154_mlme_wpan` exports `struct ieee802154_mlme_ops` for the stack.

## Control Flow
- Start request asserts RTNL, requires a short address, sets PAN ID/short address on the netdev, changes channel/page, and updates LLSEC PAN/hwaddr/coordinator fields.
- Set-MAC-params updates cached PHY/MAC settings first, then calls optional driver operations only when the PHY advertises the related capability flags.
- Get-MAC-params reads current cached settings from `wpan_dev` and `wpan_phy`.

## Dependencies
- Uses cfg802154/mac802154 public headers and internal `ieee802154_i.h` plus `driver-ops.h`.
- Relies on `mac802154_dev_set_page_channel()` and MIB wrappers from `mib.c`.
- Driver interaction goes through `drv_set_tx_power()`, `drv_set_cca_mode()`, and `drv_set_cca_ed_level()`.

## Integration Points
- The exported `mac802154_mlme_wpan` ops are consumed by IEEE 802.15.4 netdevice/cfg paths.
- LLSEC operations bridge userspace/security configuration to `llsec.c` through `mib.c`.
- PAN start coordinates channel state, netdev addressing, and LLSEC parameters.

## Risks
- PHY/MAC cached state is updated before driver calls; if a later driver callback fails, cached state may already reflect the requested value.
- `BUG_ON(addr->mode != IEEE802154_ADDR_SHORT)` makes the start path intolerant of unexpected caller input.
- RTNL assumptions are enforced by `ASSERT_RTNL()` and must be honored by callers.

## Test/Build Signals
- Build requires the internal driver ops and MIB functions to be present.
- Runtime signal is driver callback return values during set operations.
- No direct tests are in this file.
