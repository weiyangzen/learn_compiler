# Research: sources/linux/net/ieee802154/nl-mac.c

## Purpose

`nl-mac.c` implements the older IEEE 802.15.4 generic netlink MAC-management and link-layer security handlers. It translates netlink attributes into MLME operations on WPAN netdevices, reports interface/MAC state, starts/scans/associates/disassociates PANs, and manages LLSEC keys, devices, device keys, and security levels.

## Important APIs and Data Structures

- MAC management handlers include `ieee802154_associate_req()`, `ieee802154_associate_resp()`, `ieee802154_disassociate_req()`, `ieee802154_start_req()`, `ieee802154_scan_req()`, `ieee802154_list_iface()`, `ieee802154_dump_iface()`, and `ieee802154_set_macparams()`.
- LLSEC handlers include `ieee802154_llsec_getparams()`, `ieee802154_llsec_setparams()`, add/delete/dump functions for keys, devices, device keys, and security levels.
- Helpers include `ieee802154_nl_get_dev()`, `ieee802154_nl_fill_iface()`, `ieee802154_nl_start_confirm()`, `nla_get_hwaddr()`, `nla_put_hwaddr()`, and short-address conversion helpers.
- `struct llsec_dump_data` carries state for multipart LLSEC dumps.

## Control Flow

Each request handler validates required attributes, obtains an IEEE 802.15.4 netdevice by name or index, checks that the relevant MLME or LLSEC operation exists, translates netlink attributes into `ieee802154_addr`, `ieee802154_mac_params`, or LLSEC descriptors, invokes the driver stack callback, and drops the device reference. Interface-listing paths build generic netlink replies or multipart dumps with current PAN ID, short address, hardware address, and optional MAC parameters.

LLSEC dumps iterate all WPAN netdevices in the request netns, lock each LLSEC table through MLME operations, fill multipart records for the requested table type, and update netlink callback cursors. Add operations require `NLM_F_CREATE | NLM_F_EXCL` for keys/devices/devkeys/seclevels.

## Dependencies

The file depends on generic netlink, netdevice lookup, ARPHRD_IEEE802154 filtering, AF IEEE 802.15.4 address helpers, cfg802154 and IEEE 802.15.4 netdevice structures, MLME operation tables, LLSEC structures, rtnetlink locking, and the message helpers declared in `ieee802154.h`.

## Integration Points

`netlink.c` registers these handlers in the older IEEE802154 generic netlink family. `nl_policy.c` validates attribute types before handlers run. Driver or mac802154 MLME operations execute the actual MAC actions and LLSEC table changes. `core.c` maintains the netdevice/PHY state being queried.

## Risks

Several handlers are sensitive to endian conversion for short, PAN, and extended addresses. Many operations rely on optional MLME/LLSEC callbacks and must return `-EOPNOTSUPP` when absent. Dump cursors span devices and nested LLSEC lists, so pagination changes can duplicate or skip records. Some lookup paths use `init_net` for name/index resolution, which is a namespace behavior to preserve or consciously change.

## Test and Build Signals

Build signals include all handlers resolving in `netlink.c` and compatibility with the MLME/LLSEC operation structures. Runtime signals include valid associate/disassociate/start/scan requests reaching callbacks, interface dumps showing current MAC parameters, LLSEC add/delete/list operations honoring creation flags, and clean table lock/unlock behavior under multipart dumps.
