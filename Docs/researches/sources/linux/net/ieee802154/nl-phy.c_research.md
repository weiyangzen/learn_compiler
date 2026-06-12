# Research: sources/linux/net/ieee802154/nl-phy.c

## Purpose

`nl-phy.c` implements older generic netlink handlers for listing IEEE 802.15.4 PHYs and creating or deleting virtual WPAN interfaces.

## Important APIs and Data Structures

- PHY reporting uses `ieee802154_nl_fill_phy()`, `ieee802154_list_phy()`, `ieee802154_dump_phy_iter()`, and `ieee802154_dump_phy()`.
- Interface lifecycle handlers are `ieee802154_add_iface()` and `ieee802154_del_iface()`.
- Dump state is carried by `struct dump_phy_data`.
- Driver-facing operations are called through `rdev_add_virtual_intf_deprecated()` and `rdev_del_virtual_intf_deprecated()`.

## Control Flow

PHY list requests validate a null-terminated PHY name, find the PHY, allocate a reply skb, and fill name, current page/channel, and supported channel/page bitmap data. PHY dumps iterate all PHY devices and emit multipart records, tracking progress in `cb->args[0]`.

Interface creation validates PHY and optional device names, resolves type and optional hardware address, calls the deprecated virtual-interface add operation, optionally sets the MAC address under RTNL, and replies with PHY/device names. Interface deletion resolves a netdevice by name, verifies it is IEEE 802.15.4 and optionally belongs to the requested PHY, calls the deprecated delete operation under RTNL, and replies with the deleted names.

## Dependencies

The file depends on generic netlink, rtnetlink, cfg802154, AF IEEE 802.15.4, IEEE 802.15.4 netdevice types, PHY lookup/iteration from `core.c`, rdev wrappers, and local netlink message helpers.

## Integration Points

`netlink.c` registers these handlers for `IEEE802154_LIST_PHY`, `IEEE802154_ADD_IFACE`, and `IEEE802154_DEL_IFACE`. `core.c` provides PHY registry and device state. Driver cfg802154 operations perform the actual interface creation/deletion.

## Risks

Name attributes must be null-terminated and below `IFNAMSIZ`. The local source contains a duplicated `if (IS_ERR(dev)) {` sequence in `ieee802154_add_iface()`, which is a build-risk signal for this snapshot. Interface deletion must handle device references carefully because the device is removed before the reply is sent. Deprecated rdev operations keep this path tied to older driver callbacks.

## Test and Build Signals

Build signals include successful compilation of the `ieee802154_add_iface()` error path and all deprecated rdev symbols resolving. Runtime signals include `LIST_PHY` replies with supported channel/page lists, multipart PHY dumps without skipped entries, successful interface add/delete against drivers implementing deprecated callbacks, and correct failure for malformed names or wrong device types.
