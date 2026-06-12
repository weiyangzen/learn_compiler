# Research: sources/linux/net/ethtool/netlink.c

## Purpose
`netlink.c` is the central generic netlink implementation for ethtool. It defines the ethtool generic netlink family, common header parsing and reply creation, generic GET/SET/dump/notify dispatch, per-PHY dump support, socket-private cleanup, netdevice event handling, and registration of all ethtool netlink operations.

## Important APIs/Data Structures
- `ethtool_genl_family` defines family name, version, namespace support, parallel ops, command table, multicast groups, and socket private storage.
- Header policies `ethnl_header_policy`, `_stats`, `_phy`, and `_phy_stats` validate device identity, flags, stats requests, and optional PHY index.
- `ethnl_parse_header_dev_get()` resolves a netdevice by ifindex or name, validates matching identity, stores flags and optional PHY index, and takes a netdevice reference.
- `ethnl_req_get_phydev()` resolves either the netdevice default PHY or a PHY from link topology by index.
- `ethnl_ops_begin()` and `ethnl_ops_complete()` wrap runtime PM, netdevice state checks, netdev ops lock assertion, and driver begin/complete hooks.
- `struct ethnl_dump_ctx` and `struct ethnl_perphy_dump_ctx` hold dump iteration state.
- `ethnl_default_requests[]` maps user commands to `struct ethnl_request_ops`.
- `ethnl_default_doit()`, `ethnl_default_dumpit()`, `ethnl_default_set_doit()`, and `ethnl_default_notify()` implement generic request execution.
- `ethtool_genl_ops[]` is the command registration table for all supported GET, SET, and ACT messages.

## Control Flow
GET `doit` commands allocate request and reply objects based on the selected request ops, parse the common header and optional request-specific fields, prepare data under RTNL and device ops lock, size and allocate the reply, fill it, run cleanup, release references, and reply. Default dumps parse once at start, then iterate netdevices, preparing and filling one message per device. Per-PHY dumps preserve an optional target ifindex and iterate PHY indexes in each device link topology.

SET commands parse and optionally validate request data, lock RTNL and device ops, allocate a pending netdev config copy, run `ethnl_ops_begin()`, invoke the request ops setter, swap pending config into `dev->cfg`, emit a notification when the setter reports a modification, and unwind locks and references. Notifications allocate compact-bitset request/reply objects, prepare current state with the original request extension data copied after `ethnl_req_info`, multicast through the monitor group, and skip if netlink is not initialized.

The init path registers the generic netlink family, enables notification emission, and registers a netdevice notifier. The notifier emits feature-change notifications and blocks `NETDEV_PRE_UP` while module firmware flashing is active.

## Dependencies
This file depends on generic netlink, netdevice locking and iteration, runtime PM, PHY link topology, socket private storage, multicast groups, and every request ops object declared in ethtool common headers. It also depends on `module_fw.h` for socket cleanup during firmware flashing.

## Integration Points
All focused files in this work item integrate here through request ops or policies: link info, link modes, link state, pause, MM, module, PHY, PLCA, privflags, PHC vclocks, and MSE. Legacy ioctl code integrates through `ethtool_notify()`, which calls `ethnl_notify()`. Module flashing uses socket private state set by `ethnl_sock_priv_set()` and destroyed by `ethnl_sock_priv_destroy()`.

## Risks
Generic dispatch depends on each request ops object reporting accurate `req_info_size`, `reply_data_size`, `reply_size()`, and cleanup behavior; mismatches can cause leaks or `-EMSGSIZE` warnings. Dump paths intentionally ignore device filters for per-device dumps but preserve them for per-PHY dumps, which can be surprising. SET uses `dev->cfg_pending` swapping, so errors must leave `dev->cfg` tied back correctly. Parallel generic netlink ops require careful device locking in every path.

## Test/Build Signals
Build signals include complete registration of `ethtool_genl_ops[]`, no missing request ops symbols, and successful `subsys_initcall`. Runtime tests should cover GET, SET, dump, per-PHY dump with and without a target device, notification multicast, socket-private cleanup for module flashing, device name/ifindex mismatch errors, missing header errors, stats flag validation by subcommands, and `NETDEV_PRE_UP` blocking during module firmware flash.
