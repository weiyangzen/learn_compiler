# Research: sources/linux/net/mctp/device.c

## Purpose
`device.c` manages MCTP per-netdevice state, MCTP EID address configuration, netlink address notifications/dumps, link AF attributes, netdevice registration hooks, and exported registration helpers for MCTP-specific devices.

## Important APIs/Data Structures
- Public helpers: `__mctp_dev_get()`, `mctp_dev_get_rtnl()`, `mctp_dev_hold()`, `mctp_dev_put()`, `mctp_dev_release_key()`, `mctp_dev_set_key()`, `mctp_register_netdev()`, and `mctp_unregister_netdev()`.
- `struct mctp_dev` is attached to `net_device::mctp_ptr`, reference-counted, RCU-freed, and stores EID addresses, network id, binding type, and optional device ops.
- RTNL handlers implement `RTM_NEWADDR`, `RTM_DELADDR`, and `RTM_GETADDR` for AF_MCTP.

## Control Flow
- Netdevice notifier auto-registers known device types (`ARPHRD_MCTP`, loopback, and `ARPHRD_NONE`) and unregisters MCTP state on netdev removal.
- Address add validates device/MCTP state and unicast EID, prevents duplicates, grows the address array, notifies netlink, and adds a local route.
- Address delete removes the associated local route, compacts the address array, and sends a delete notification.
- Link AF get/set exposes and updates the MCTP network id and reports physical binding.
- Device unregister clears the RCU pointer, removes routes/neighbours for the device, and drops the final reference.

## Dependencies
- Uses RTNL, RCU, netdevice notifiers, rtnetlink AF ops, address netlink helpers, and MCTP route/neighbour cleanup APIs.
- Depends on `mctp_route_add_local()`, `mctp_route_remove_local()`, `mctp_route_remove_dev()`, and `mctp_neigh_remove_dev()`.

## Integration Points
- Route lookups and packet input acquire `mctp_dev` references through `__mctp_dev_get()`.
- Socket/key flow code stores device references on `mctp_sk_key`.
- Userspace configures MCTP EIDs and network ids through rtnetlink.

## Risks
- Address array updates use spinlocks only around pointer/count swaps; readers must use the same lock or RTNL assumptions.
- `mctp_rtm_deladdr()` removes routes before removing the address; partial failure can leave address state unchanged.
- Auto-registration of `ARPHRD_NONE` devices is broad and relies on type matching.
- Refcount/RCU lifetime must be correct because routes, neighbours, keys, and packet paths all hold device pointers.

## Test/Build Signals
- KUnit utilities create synthetic `ARPHRD_MCTP` devices and depend on automatic `mctp_ptr` registration.
- Netlink address handlers provide runtime signals through RTM_NEWADDR/DELADDR notifications.
