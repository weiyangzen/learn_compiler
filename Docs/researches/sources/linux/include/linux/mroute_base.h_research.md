# Research: sources/linux/include/linux/mroute_base.h

## Purpose
`mroute_base.h` defines protocol-independent multicast routing tables, VIFs, MFC cache entries, notifier payloads, lookup helpers, and proc/netlink iteration support shared by IPv4 and IPv6.

## Important APIs/Data Structures
Important structures are `vif_device`, `vif_entry_notifier_info`, `mr_mfc`, `mfc_entry_notifier_info`, `mr_table_ops`, `mr_table`, `mr_vif_iter`, and `mr_mfc_iter`. It defines MFC flags, `MAXVIFS`, `VIF_EXISTS()`, notifier helpers, refcount helpers `mr_cache_get/put` style via `mr_cache_hold()`/`mr_cache_put()`, table allocation/free declarations, MFC lookup functions, route fill/dump functions, and proc seq iteration helpers.

## Control Flow
Protocol code initializes VIFs and multicast routing tables, inserts resolved and unresolved MFC entries, looks up cache entries by protocol-specific keys, notifies fib listeners on VIF/MFC events, dumps routes through netlink/proc iterators, and releases cache entries through refcounted RCU callbacks.

## Dependencies
It depends on net devices, rhashtable types, spinlocks, network namespaces, sockets, fib notifier infrastructure, and IPv4 fib dump filter types.

## Integration Points
Shared by `mroute.h` and `mroute6.h` implementations, fib notification, `/proc/net` multicast route views, rtnetlink route dumping, and hardware offload notification paths.

## Risks
RCU/refcount and lock ordering are critical for MFC lifetime and proc iteration. Common structs must remain layout-compatible with IPv4/IPv6 wrappers. `MAXVIFS` is shared between UAPI variants and must remain consistent.

## Test/Build Signals
Build with `CONFIG_IP_MROUTE_COMMON`, procfs, IPv4 and IPv6 multicast routing variants. Runtime signals include VIF add/delete notifications, MFC cache lookup/dump, unresolved queue expiry, proc seq iteration, and refcounted RCU frees.
