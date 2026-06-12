# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_config.c

## Purpose
This file implements the RMNET rtnl-link configuration engine. It registers the `rmnet` link kind, creates and deletes RMNET virtual devices on top of real devices, manages mux endpoints, supports bridge association, handles link attribute changes, and cleans up when real devices unregister.

## Important APIs/Data Structures
- `rmnet_policy` validates `IFLA_RMNET_MUX_ID` and `IFLA_RMNET_FLAGS`.
- `rmnet_link_ops` defines rtnl callbacks: validate, newlink, dellink, changelink, get_size, fill_info, and setup through `rmnet_vnd_setup`.
- Public helpers include `rmnet_get_port_rtnl()`, `rmnet_get_port_rcu()`, `rmnet_get_endpoint()`, `rmnet_add_bridge()`, and `rmnet_del_bridge()`.
- `struct rmnet_port`, `struct rmnet_endpoint`, and `struct rmnet_priv` are defined in `rmnet_config.h`.
- `rmnet_dev_notifier` watches real-device unregister and MTU changes.

## Control Flow
Module init registers a netdevice notifier and the rtnl link ops. `rmnet_newlink()` resolves the real device from `IFLA_LINK`, allocates an endpoint, registers the real device RX handler if needed, creates the VND, links it as an upper device, adds the endpoint to the mux hash bucket, and applies data-format flags. `rmnet_dellink()` removes bridge state if present, deletes the endpoint, unlinks upper devices, unregisters the real device when no endpoints remain, and queues the VND for unregister. Change-link can move a mux ID and update data-format flags, rolling back on invalid MTU. Notifier cleanup force-removes RMNET state when a real device unregisters.

## Dependencies
The file depends on Linux netlink/rtnetlink, netdevice, notifier, RCU/hlist, and module APIs. It calls sibling RMNET helpers from `rmnet_handlers.h`, `rmnet_vnd.h`, `rmnet_private.h`, and `rmnet_map.h`.

## Integration Points
The registered rtnl link kind is `"rmnet"` and module alias is `rtnl-link-rmnet`. Data packets enter through `rmnet_rx_handler` registered on real devices. Virtual-device creation/deletion is delegated to `rmnet_vnd_*`, aggregation to `rmnet_map_tx_aggregate_*`, and bridge mode is represented in `rmnet_port`.

## Risks
Most functions require RTNL locking; misuse outside rtnl context can race endpoint and rx_handler state. Mux ID uniqueness is enforced per real device, but changing mux IDs requires correct RCU hlist updates. Bridge mode is mutually exclusive with multi-endpoint muxing; incorrect mode transitions can leave upper-device links or registered real devices behind. Data-format changes can invalidate MTU and must be rolled back, as this file does.

## Test/Build Signals
Build with `CONFIG_RMNET`. Runtime signals include successful `ip link add link <real> name <vnd> type rmnet mux_id <id>`, correct `ip -d link` fill-info output for mux/flags, rejection of duplicate/invalid mux IDs, cleanup on real-device unregister, and bridge add/delete behavior through RMNET control paths.
