# Research: sources/linux/net/ethtool/ioctl.c

## Purpose
`ioctl.c` implements the legacy `SIOCETHTOOL` ioctl entry point and helper exports used by drivers and other ethtool code. It translates many historical userspace structures into modern kernel `ethtool_ops` calls, preserves backward compatibility for old commands, and bridges selected legacy operations to newer subsystems such as devlink and ethtool netlink notifications.

## Important APIs/Data Structures
- `dev_ethtool()` is the exported ioctl entry point. It copies the ethtool command from userspace, allocates `struct ethtool_devlink_compat`, takes RTNL, calls `__dev_ethtool()`, then performs deferred devlink compatibility work for flash and driver info.
- `__dev_ethtool()` resolves the netdevice, checks permissions, locks device operations, runs `ethtool_ops->begin/complete`, dispatches the command switch, and emits feature-change notifications.
- Link setting helpers include `__ethtool_get_link_ksettings()`, `ethtool_intersect_link_masks()`, legacy bitmap converters, `ethtool_virtdev_validate_cmd()`, and `ethtool_virtdev_set_link_ksettings()`.
- Feature and flag paths manipulate `dev->features`, `dev->wanted_features`, `dev->hw_features`, `NETIF_F_ETHTOOL_BITS`, and legacy `ETH_FLAG_*` values.
- RSS/RX NFC handling uses `struct ethtool_rxfh_param`, `struct ethtool_rxfh_context`, `dev->ethtool->rss_lock`, `dev->ethtool->rss_ctx`, flow-type validators, and `netdev_rss_key_fill()`.
- EEPROM, module, WOL, EEE, coalesce, rings, channels, pause, stats, tunables, FEC, timestamping, dump, and physical-identification commands each have focused helper functions around a matching `ethtool_ops` callback.
- `struct ethtool_rx_flow_key`, `struct ethtool_rx_flow_match`, and `struct ethtool_rx_flow_rule_create()` translate supported ethtool RX flow specs into flow dissector keys and one flow action.

## Control Flow
Userspace passes an `ifreq` and command-specific buffer. `dev_ethtool()` reads the command and preloads flash state when needed, then `__dev_ethtool()` resolves `ifr->ifr_name`, handles the special `ETHTOOL_PERQUEUE` subcommand, and allows only a whitelist of read-only commands without `CAP_NET_ADMIN`. It then enters the device operation critical section, validates device presence, invokes optional `begin`, dispatches by `ethcmd`, invokes optional `complete`, reports feature changes, drops runtime PM, and unlocks.

Read commands generally copy a small header from userspace, query a driver callback, allocate temporary storage for variable-size payloads, and copy results back. Set commands copy userspace input, validate sizes, reserved fields, masks, or ranges, call a driver setter, and often call `ethtool_notify()` for the corresponding netlink notification. RSS commands are more involved: they validate indirection tables against RX ring count, serialize with `rss_lock`, support master and per-context RSS state, create or remove contexts through xarray tracking, and notify `ETHTOOL_MSG_RSS_*` events.

The flow-rule helper at the end does not handle ioctls directly. It creates an internal flow rule from ethtool RX classification inputs, fills flow dissector offsets and masks for Ethernet, IPv4, IPv6, TCP/UDP, VLAN, and destination MAC extension matches, and sets one action: drop, wake, or queue.

## Dependencies
This file depends heavily on `struct net_device`, `struct ethtool_ops`, PHY APIs, SFP APIs, devlink compatibility helpers, runtime PM, RTNL and netdev operation locks, xarray RSS context storage, flow dissector/offload structures, userspace copy helpers, and constants from `linux/ethtool.h` and `linux/ethtool_netlink.h`. It includes `common.h` for shared ethtool names, conversion helpers, notification declarations, and validation helpers supplied elsewhere in the ethtool subsystem.

## Integration Points
The ioctl dispatcher is the legacy counterpart to the netlink implementation. Successful setters call `ethtool_notify()` with netlink notification IDs such as link info, link modes, WOL, coalesce, rings, channels, pause, EEE, debug, privflags, and RSS. Module EEPROM reads prefer SFP bus and PHY driver hooks before `ethtool_ops`. Flash and driver-info paths can defer to devlink compatibility outside RTNL. Driver-facing exports let virtual drivers reuse link-setting validation, generic timestamp info, carrier status, RSS key seeding, and RX flow-rule construction.

## Risks
The primary risks are userspace ABI compatibility and copy length handling. Many paths use variable-length user buffers, legacy structs, compat layout conversions, and two-step size handshakes, so off-by-one and stale userspace modification bugs are a concern. RSS context operations must keep driver state, xarray tracking, and notifications consistent on failures. Several commands deliberately drop RTNL or allocate large temporary buffers, which raises lifetime and rollback concerns. Firmware flashing and module EEPROM access are blocked while module firmware updates are in progress, but missed checks could expose inconsistent module state.

## Test/Build Signals
Useful build signals are compiler coverage for the many `BUILD_BUG_ON()` layout checks, `static_assert(GTPU_DL_V6_FLOW + 1 == __FLOW_TYPE_COUNT)`, and exported symbol references. Runtime signals include successful legacy `ethtool` ioctl commands for link settings, features, RSS, rings, channels, stats, EEPROM, module info, and flow steering. Regression tests should include 32-bit compat RX NFC layout, compact and oversized buffers, permission failures, no-op setters, notification emission, RSS context create/delete rollback, and devices lacking specific `ethtool_ops`.
