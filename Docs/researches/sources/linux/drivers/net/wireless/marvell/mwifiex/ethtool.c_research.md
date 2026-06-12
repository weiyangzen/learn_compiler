# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/ethtool.c

## Purpose

`ethtool.c` provides the mwifiex netdevice ethtool operations for Wake-on-LAN configuration. It maps generic ethtool WoL flags to the driver's host-sleep condition bitmap stored in `adapter->hs_cfg.conditions`.

## Important APIs/Data Structures

- `mwifiex_ethtool_get_wol()` fills `struct ethtool_wolinfo` with supported wake modes and currently configured wake options.
- `mwifiex_ethtool_set_wol()` validates requested wake options and updates host-sleep conditions.
- `const struct ethtool_ops mwifiex_ethtool_ops` exposes `.get_wol` and `.set_wol` for netdevices.
- Supported ethtool flags are `WAKE_UCAST`, `WAKE_MCAST`, `WAKE_BCAST`, and `WAKE_PHY`.
- Firmware/driver host-sleep bits include `HS_CFG_COND_UNICAST_DATA`, `HS_CFG_COND_MULTICAST_DATA`, `HS_CFG_COND_BROADCAST_DATA`, `HS_CFG_COND_MAC_EVENT`, and `HS_CFG_COND_DEF`.

## Control Flow

`get_wol` retrieves `struct mwifiex_private` from the netdevice, reads little-endian host-sleep conditions, advertises the supported wake flags, and maps each condition bit into `wol->wolopts`. The default condition value means no explicit wake option is reported.

`set_wol` rejects any unsupported ethtool bits with `-EOPNOTSUPP`, builds a new condition bitmap from requested unicast, multicast, broadcast, and PHY wake flags, sets the default condition when no wake options are requested, converts to little-endian, and stores it on the adapter. It does not send a firmware command directly; later host-sleep configuration consumes the stored conditions.

## Dependencies

The file includes `main.h` for `mwifiex_netdev_get_priv()`, adapter/private structures, host-sleep condition constants, and endian helpers. It depends on Linux netdevice and ethtool definitions through included driver headers.

## Integration Points

- `cfg80211.c` assigns `dev->ethtool_ops = &mwifiex_ethtool_ops` when creating virtual interfaces.
- `cfg80211.c` suspend/WoWLAN code reads `adapter->hs_cfg.conditions`, combining ethtool-configured conditions with cfg80211 wake triggers before programming host sleep.
- `debugfs.c` host-sleep configuration can also mutate or read host-sleep settings, so ethtool and debugfs share adapter-level wake configuration.

## Risks

WoL configuration is adapter-wide, not visibly per-interface in this file, even though ethtool is called through a netdevice. `set_wol` only updates cached driver state and does not validate whether firmware can currently accept host-sleep configuration. `get_wol` reports support unconditionally for the four flags, so capability differences by firmware or bus are not represented here.

## Test/Build Signals

Build success requires `mwifiex_ethtool_ops` to match the kernel ethtool API signature. Runtime signals include `ethtool -s <dev> wol ...` accepting only unicast/multicast/broadcast/phy combinations, `ethtool <dev>` reflecting mapped wake flags, and suspend paths using the selected host-sleep conditions for WoWLAN behavior.
