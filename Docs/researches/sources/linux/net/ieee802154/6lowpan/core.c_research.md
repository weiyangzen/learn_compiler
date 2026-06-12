# Research: sources/linux/net/ieee802154/6lowpan/core.c

## Purpose

`core.c` implements the IEEE 802.15.4 6LoWPAN netdevice core. It registers the rtnetlink `"lowpan"` link kind, creates one lowpan interface over a WPAN netdevice, manages open/close RX packet handler registration, tracks the backing WPAN device, and initializes module-wide fragment reassembly and netdevice notifier state.

## Important APIs and Data Structures

- Link lifecycle functions are `lowpan_newlink()`, `lowpan_dellink()`, `lowpan_validate()`, `lowpan_setup()`, and `lowpan_link_ops`.
- Netdevice operations are `lowpan_netdev_ops`, with `lowpan_open()`, `lowpan_stop()`, `lowpan_neigh_construct()`, `lowpan_get_iflink()`, and `lowpan_xmit()`.
- Header operations use `lowpan_header_ops` and `lowpan_header_create()`.
- Module lifecycle is `lowpan_init_module()` and `lowpan_cleanup_module()`.
- `lowpan_device_event()` removes lowpan devices when their backing WPAN netdevice unregisters.

## Control Flow

Module initialization initializes fragment infrastructure, registers the lowpan rtnl link, then registers a netdevice notifier. Creating a lowpan link validates `IFLA_LINK`, holds the backing IEEE 802.15.4 netdevice, rejects non-WPAN or already-attached devices, copies the hardware address, derives headroom/tailroom, sets neighbour private length, registers the lowpan device with the generic lowpan core, and stores the lowpan pointer on the backing `wpan_dev`.

Opening the first lowpan device registers the RX packet handler via `lowpan_rx_init()`, and closing the last one unregisters it. Deleting a lowpan link clears the backing pointer, unregisters the lowpan netdevice, and drops the held backing-device reference.

## Dependencies

The file depends on netdevice APIs, rtnetlink link operations, IEEE 802.15.4 netdevice types, IPv6 header sizing, generic 6LoWPAN registration, neighbour private data, netdevice notifiers, and private 6LoWPAN helpers from `6lowpan_i.h`.

## Integration Points

`rx.c` provides `lowpan_rx_init()`/`lowpan_rx_exit()`, `tx.c` provides `lowpan_header_create()` and `lowpan_xmit()`, and `reassembly.c` provides fragment subsystem lifecycle. The backing `wpan_dev->lowpan_dev` field links this virtual netdevice to the lower IEEE 802.15.4 interface.

## Risks

`open_count` is global, so RX packet handler registration depends on balanced lowpan open/stop calls across devices. `lowpan_device_event()` calls `lowpan_dellink()` during backing-device unregister with `head` set to `NULL`, so teardown must remain safe in notifier context. Namespace immutability and `params->link_net` checks prevent lowpan/backing netdevice namespace mismatches. Only one lowpan interface is allowed per WPAN device.

## Test and Build Signals

Build signals include successful `MODULE_ALIAS_RTNL_LINK("lowpan")` registration and linkage with RX/TX/reassembly objects. Runtime signals include `ip link add link wpanX type lowpan` success, `-EBUSY` for a second lowpan over the same WPAN device, RX handler registration only while devices are open, and automatic lowpan deletion when the backing WPAN netdevice unregisters.
