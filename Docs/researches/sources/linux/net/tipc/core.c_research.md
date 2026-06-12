# Research: sources/linux/net/tipc/core.c

## Purpose
`core.c` is the TIPC module and per-network-namespace lifecycle implementation. It initializes global tunables, registers pernet state, starts sockets, topology server, bearer notifier, netlink interfaces, and tears everything down in reverse order.

## Important APIs/Data Structures
The file defines global `tipc_net_id` and `sysctl_tipc_rmem`. Per-net lifecycle functions are `tipc_init_net()`, `tipc_exit_net()`, and `tipc_pernet_pre_exit()`. Pernet operation blocks are `tipc_pernet_pre_exit_ops`, `tipc_net_ops`, and `tipc_topsrv_net_ops`. Module lifecycle functions are `tipc_init()` and `tipc_exit()`.

## Control Flow
Module init logs activation, initializes receive buffer defaults, registers sysctl support, registers per-net TIPC storage, initializes sockets, registers topology server pernet ops, registers pre-exit cleanup, registers bearer netdevice notifier, starts generic netlink and compatibility netlink, then reports single-node mode. Per-net init initializes `struct tipc_net` fields, random seed, node list, crypto if configured, socket hash table, name table, broadcast link, and loopback packet tap. Per-net exit detaches loopback, stops the TIPC network, cancels finalize work, stops broadcast, name table, socket hash table, crypto, and waits for outstanding workqueue count. Module exit stops netlink, bearers, pernet ops, sockets, and sysctl.

## Dependencies
This file depends on internal TIPC headers for name table, subscriptions, bearer, net, socket, broadcast, node, and crypto. It also depends on Linux module and pernet APIs, workqueues, random bytes, sysctl conditionals, and optional crypto support.

## Integration Points
`core.h` declares the shared `struct tipc_net` used here. `bearer.c` supplies bearer setup/cleanup and loopback attach/detach. `bcast.c` supplies broadcast lifecycle. Socket, name table, topsrv, node, netlink, and crypto modules are sequenced by this file.

## Risks
Initialization unwind order must mirror successful setup or per-net resources leak. Per-net exit must wait for finalize work and queued work before freeing state. Optional crypto and sysctl paths must compile out cleanly. The source contains a duplicated-looking `tipc_netlink_start()` line in this subset, which makes build validation especially important.

## Test/Build Signals
Signals include successful `tipc` module build/load/unload, logs for activation and single-node mode, per-net namespace creation/destruction, sysctl registration, socket hash and name table init, broadcast link creation, bearer notifier registration, netlink family availability, and clean unload with no outstanding work.
