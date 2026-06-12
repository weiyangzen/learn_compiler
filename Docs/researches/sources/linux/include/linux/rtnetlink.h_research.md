# Research: sources/linux/include/linux/rtnetlink.h

## Purpose
This header declares rtnetlink notification helpers and RTNL locking APIs used for network configuration changes and route/netdevice notifications.

## Important APIs/Data Structures
Key APIs include `rtnetlink_send()`, `rtnetlink_maybe_send()`, `rtnl_unicast()`, `rtnl_notify()`, `rtmsg_ifinfo*()`, `rtnl_lock()`, `rtnl_unlock()`, `rtnl_trylock()`, `rtnl_lock_interruptible()`, `rtnl_lock_killable()`, `refcount_dec_and_rtnl_lock()`, `rtnl_dereference()`, `rcu_dereference_rtnl()`, `rcu_replace_pointer_rtnl()`, per-net RTNL variants under `CONFIG_DEBUG_NET_SMALL_RTNL`, ingress/egress queue helpers, and default FDB/bridge dump helpers. `struct ndo_fdb_dump_context` tracks bridge FDB dump indices.

## Control Flow
Network configuration writers acquire RTNL, mutate netdevice or namespace state, then send rtnetlink notifications if echo flags or listeners require them. RCU-protected pointers can be dereferenced under RTNL through checked macros. In small-RTNL debug mode, lock operations can be scoped to a network namespace.

## Dependencies
The header depends on mutexes, netdevice definitions, wait queues, refcounts, rwsems, and UAPI rtnetlink constants. It also relies on netlink socket listener checks and RCU/lockdep helpers available through networking headers.

## Integration Points
Netdevice registration, link state changes, bridge/FDB operations, ingress/egress queue setup, namespace operations, and rtnetlink message handlers all integrate here. `pernet_ops_rwsem`, `net_rwsem`, and unregister wait state expose global network lifecycle coordination points.

## Risks
RTNL is a global serialization point in the default path; missing assertions can create races with RCU-protected netdevice fields. Notification code must handle `NULL` skb through `rtnetlink_maybe_send()`. Small-RTNL debug mode changes lock granularity, so code relying on global RTNL side effects can be exposed.

## Test/Build Signals
Build with `CONFIG_PROVE_LOCKING`, `CONFIG_DEBUG_NET_SMALL_RTNL`, ingress, and egress options. Runtime signals include link notifications, echo/listener notification checks, FDB dump/add/delete, netdevice unregister waits, and lockdep validation of RTNL dereferences.
