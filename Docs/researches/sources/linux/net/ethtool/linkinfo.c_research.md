# Research: sources/linux/net/ethtool/linkinfo.c

## Purpose
`linkinfo.c` implements the ethtool netlink LINKINFO get/set family. It exposes non-mode link metadata such as port type, PHY address, MDI-X status/control, and transceiver type, and lets userspace update a limited subset through `set_link_ksettings`.

## Important APIs/Data Structures
- `struct linkinfo_req_info` embeds the common `ethnl_req_info`.
- `struct linkinfo_reply_data` carries `struct ethtool_link_ksettings`, with `lsettings` pointing at `ksettings.base`.
- `ethnl_linkinfo_get_policy` and `ethnl_linkinfo_set_policy` define accepted netlink attributes.
- `linkinfo_prepare_data()` calls `__ethtool_get_link_ksettings()` under `ethnl_ops_begin()/ethnl_ops_complete()`.
- `ethnl_set_linkinfo()` reads current settings, applies `ethnl_update_u8()` to mutable fields, and calls `dev->ethtool_ops->set_link_ksettings()` only when data changed.
- `ethnl_linkinfo_request_ops` registers callbacks for the generic netlink dispatcher.

## Control Flow
GET requests are parsed by the common netlink layer, then `linkinfo_prepare_data()` retrieves current link ksettings. `linkinfo_reply_size()` reserves space for all exported u8 fields, and `linkinfo_fill_reply()` writes the attributes. SET requests first validate that both get and set ksettings callbacks exist. The setter reads current settings, updates port, PHY address, and MDI-X control from optional attributes, returns zero on no-op, or applies the full ksettings structure through the driver callback and requests a LINKINFO notification.

## Dependencies
The file depends on `common.h` for ethtool helper declarations and `netlink.h` for generic request plumbing and update helpers. It relies on the driver-provided `get_link_ksettings` and `set_link_ksettings` hooks and on shared kernel `struct ethtool_link_ksettings` semantics.

## Integration Points
`ethnl_linkinfo_request_ops` is consumed by `netlink.c` for `ETHTOOL_MSG_LINKINFO_GET`, `ETHTOOL_MSG_LINKINFO_SET`, and `ETHTOOL_MSG_LINKINFO_NTF`. The same underlying driver state is also reached through the legacy ioctl link setting paths in `ioctl.c` and through link modes handling in `linkmodes.c`.

## Risks
Because this setter writes back the complete ksettings structure, drivers must preserve unrelated fields correctly. The netlink API exposes only selected link info fields, so stale values from the prior read are intentionally retained. A device that mutates settings asynchronously between get and set can still race at the driver level, though the core holds RTNL and netdev ops locks through the generic set path.

## Test/Build Signals
Build signals include successful reference from `netlink.c` to `ethnl_linkinfo_request_ops`. Runtime tests should cover GET on devices with and without ksettings support, SET no-op behavior, unsupported callback errors, invalid attribute types, successful changes, and notification delivery after modification.
