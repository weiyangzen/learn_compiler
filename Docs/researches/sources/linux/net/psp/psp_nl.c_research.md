# Research: sources/linux/net/psp/psp_nl.c

## Purpose
Implements PSP generic-netlink command handlers for device management, key rotation, socket association setup, and statistics export. It is the control-plane bridge between userspace PSP management tools and registered PSP-capable net devices.

## Important APIs/Data Structures
- `psp_device_get_locked()` and `psp_device_unlock()` are split-op pre/post hooks that validate `PSP_A_DEV_ID`, lock the selected `struct psp_dev`, and release an optional socket fd.
- `psp_assoc_device_get_locked()` resolves `PSP_A_ASSOC_SOCK_FD`, verifies TCP sockets, derives or validates the PSP device, and stores device/socket pointers in `genl_info::user_ptr`.
- `psp_nl_dev_get_doit()`, `psp_nl_dev_get_dumpit()`, `psp_nl_dev_set_doit()`, and `psp_nl_notify_dev()` serialize and update device capabilities/configuration.
- `psp_nl_rx_assoc_doit()` and `psp_nl_tx_assoc_doit()` allocate RX keys and install supplied TX keys on sockets.
- `psp_nl_key_rotate_doit()` advances device generation, invokes the driver key-rotation hook, and multicasts use notifications.
- `psp_nl_get_stats_doit()` and `psp_nl_get_stats_dumpit()` export mandatory device/driver statistics.

## Control Flow
Netlink requests first pass through lock helpers that find `struct psp_dev` in the global xarray and check net namespace access. Device get/dump handlers fill replies with device id, ifindex, supported PSP versions, and enabled versions. Device set validates requested versions against capabilities, calls `psd->ops->set_config()`, updates cached config, and emits a management notification.

Association commands resolve a TCP socket, locate the correct PSP device, validate PSP version, parse nested key attributes, and call socket helpers in `psp_sock.c`. RX association asks the driver to allocate an SPI/key and then binds a new `struct psp_assoc` to the socket. TX association parses a userspace key and upgrades an existing RX association to bidirectional PSP state. Key rotation prepares both reply and multicast messages, proposes a new generation, calls the driver, marks old associations stale, and increments rotation stats.

## Dependencies
Depends on generic netlink, skb/nla helpers, `psp-nl-gen.h` generated family/policy symbols, global PSP device state from `psp.h`, TCP socket validation, and driver callbacks in `struct psp_dev_ops`.

## Integration Points
This file is called by generated PSP netlink ops. It delegates socket state changes to `psp_assoc_create()`, `psp_sock_assoc_set_rx()`, `psp_sock_assoc_set_tx()`, `psp_assocs_key_rotated()`, and device/socket lookup helpers. It emits multicast notifications on `PSP_NLGRP_MGMT` and `PSP_NLGRP_USE`.

## Risks
Lock ordering is central: global device xarray lock is taken before per-device lock, and socket fd references must be dropped in the unlock hook. `psp_nl_reply_send()` assumes exactly one message per skb. Key parsing must reject invalid key lengths and SPI values or a driver could receive unusable security material. Generation updates happen before the driver callback and rely on the driver not leaving an invalid or unchanged generation.

## Test/Build Signals
Build requires PSP netlink generated headers and the PSP core. Useful signals include device dump/get/set, unsupported version rejection, TCP and non-TCP fd validation, RX then TX association sequencing, device-id/socket mismatch errors, key rotation multicast delivery, stats dump with all required counters set, and namespace access checks.
