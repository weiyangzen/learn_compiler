# Research: sources/linux/net/core/dev_api.c

## Purpose
`dev_api.c` provides public `dev_*` wrappers around lower-level `netif_*` netdevice operations. Its central role is lock adaptation: it acquires the appropriate netdev ops or device lock, invokes the implementation, and performs immediate RX-mode synchronization where user-visible operations require hardware filtering to be updated before return.

## Important APIs/data structures
- Name and alias helpers: `dev_change_name()` and `dev_set_alias()`.
- Device state helpers: `dev_change_flags()`, `dev_open()`, `dev_close()`, `netdev_state_change()`.
- Configuration helpers: `dev_set_group()`, `dev_set_mac_address_user()`, `dev_set_mac_address()`, `dev_set_mtu()`, `dev_change_tx_queue_len()`, `dev_change_carrier()`, and `dev_change_proto_down()`.
- Filtering/offload helpers: `dev_disable_lro()`, `dev_set_promiscuity()`, `dev_set_allmulti()`, `dev_eth_ioctl()`, `dev_xdp_propagate()`, and `dev_set_threaded()`.

## Control flow
Most functions follow a uniform pattern: lock with `netdev_lock_ops()` or `netdev_lock()`, call the corresponding `netif_*` function or driver operation, and unlock. Operations that can enqueue RX-mode work, such as flag, promiscuity, and allmulti changes, call `netif_rx_mode_sync()` before unlocking. `dev_set_mac_address_user()` additionally takes `dev_addr_sem` while changing the MAC address from a userspace path.

## Dependencies
The file includes `linux/netdevice.h`, `net/netdev_lock.h`, and `dev.h`. It depends on lower-level netdevice functions not defined in this file, including `netif_change_*`, `netif_set_*`, `netif_open()`, `netif_close()`, `netif_xdp_propagate()`, and driver `net_device_ops`.

## Integration points
These wrappers are used by ioctl, rtnetlink, drivers, and other networking code that need stable public APIs but should not manually coordinate netdev ops locking. `dev_ioctl.c` calls many of these wrappers for SIOC commands. RX-mode synchronization ties this file to the deferred work logic in `dev_addr_lists.c`.

## Risks
Because the file mostly enforces locking contracts, missing a lock or missing `netif_rx_mode_sync()` on a user-visible path could create races or delayed hardware state. `dev_eth_ioctl()` and similar wrappers return `-ENODEV` when a device is not present and `-EOPNOTSUPP` when the driver lacks the operation, so callers must preserve that distinction.

## Test/build signals
Many functions are exported with `EXPORT_SYMBOL()` or `EXPORT_SYMBOL_GPL()`, so build failures surface through external users. There is no direct KUnit suite in this file; indirect coverage comes through ioctl/rtnetlink paths and address-list tests for RX-mode synchronization behavior.
