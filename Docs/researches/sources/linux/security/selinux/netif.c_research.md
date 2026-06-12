# Research: sources/linux/security/selinux/netif.c

## Purpose

This file implements a small RCU-protected cache that maps network namespace/interface index pairs to SELinux interface SIDs. Network devices do not carry SELinux state directly, so the cache avoids repeated policy lookups by interface name.

## Important APIs/Data Structures

- `struct sel_netif` wraps a `netif_security_struct`, list node, and RCU head.
- `sel_netif_hash[64]`, `sel_netif_total`, and `sel_netif_lock` implement a bounded hash cache.
- `sel_netif_sid()` is the public fast lookup function.
- `sel_netif_flush()` removes cached entries on policy/cache invalidation.
- `sel_netif_init()` initializes buckets and registers a netdevice notifier.

## Control Flow

`sel_netif_sid()` first searches under `rcu_read_lock()`. On a miss, `sel_netif_sid_slow()` gets the `net_device` by index, locks the cache, checks again, asks `security_netif_sid(dev->name, sid)`, then optionally inserts an allocated cache entry. On `NETDEV_DOWN`, the notifier calls `sel_netif_kill()` to remove the matching entry. `sel_netif_flush()` walks every bucket and destroys entries.

## Dependencies

The file depends on Linux netdevice/notifier/namespace APIs, RCU list traversal, SELinux `security_netif_sid()`, `objsec.h` security structures, and `selinux_enabled_boot` gating from `security.h`.

## Integration Points

SELinux network hooks call `sel_netif_sid()` when an interface label is needed for packet or socket checks. Policy reload and AVC/cache reset paths can call `sel_netif_flush()`. Netdevice lifecycle events keep stale interface-index mappings from surviving device teardown.

## Risks

`sel_netif_flush()` uses list traversal while deleting; this requires care because ordinary `list_for_each_entry()` with deletion can be fragile if future edits change the loop. The cache is capped globally at 1024 entries and silently skips insertion on cap/allocation failure while still returning a valid SID. Namespace handling notes that container-specific network namespaces are not fully supported for policy naming.

## Test/Build Signals

Build requires netdevice notifier symbols and SELinux networking headers. Runtime signals include successful interface SID lookup, cache hit behavior after first lookup, removal on `NETDEV_DOWN`, and clean flush on policy reload without RCU use-after-free reports.
