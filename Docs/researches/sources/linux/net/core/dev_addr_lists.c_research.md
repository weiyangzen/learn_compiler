# Research: sources/linux/net/core/dev_addr_lists.c

## Purpose
`dev_addr_lists.c` implements netdevice hardware address list management for primary device addresses, secondary unicast addresses, multicast addresses, and driver RX filtering synchronization. It maintains address entries with both list ordering and rbtree lookup, handles reference/sync counters, and defers or synchronizes RX-mode updates depending on driver capabilities and locking requirements.

## Important APIs/data structures
- `struct netdev_hw_addr_list` entries are managed through helpers such as `__hw_addr_add_ex()`, `__hw_addr_del_ex()`, `__hw_addr_lookup()`, `__hw_addr_sync()`, `__hw_addr_sync_multiple()`, `__hw_addr_sync_dev()`, and `__hw_addr_ref_sync_dev()`.
- Each `struct netdev_hw_addr` carries `addr`, `type`, `refcount`, `global_use`, `synced`, and `sync_cnt`; the code uses `list_head` for iteration and an rbtree node for lookup by address/type.
- Public device-address helpers include `dev_addr_init()`, `dev_addr_flush()`, `dev_addr_mod()`, `dev_addr_add()`, and `dev_addr_del()`.
- Public unicast/multicast helpers include `dev_uc_add*()`, `dev_uc_del()`, `dev_uc_sync*()`, `dev_uc_unsync()`, `dev_mc_add*()`, `dev_mc_del*()`, `dev_mc_sync*()`, and corresponding flush/init calls.
- Snapshot/reconcile helpers `__hw_addr_list_snapshot()` and `__hw_addr_list_reconcile()` support async `ndo_set_rx_mode_async()` without holding the address lock across sleeping driver work.

## Control flow
Address add/update operations validate address length, search the rbtree, adjust global/sync/refcount state on duplicate entries, or allocate a new entry and insert it into both the rbtree and list. Delete operations locate entries, validate global/sync ownership, decrement counters, and remove the entry when `refcount` reaches zero.

Synchronization flows compare source and destination state using `sync_cnt` and `refcount`. `__hw_addr_sync_dev()` first unsyncs stale hardware entries, then invokes the driver sync callback for new entries. The ref-aware variant reports reference deltas. For async RX mode, `netif_rx_mode_run()` snapshots UC/MC lists, applies promiscuity updates, calls `ndo_set_rx_mode_async()`, then reconciles snapshot sync-count deltas back into the real lists.

RX-mode updates use either an immediate legacy path or a deferred workqueue. `__dev_set_rx_mode()` queues work when async callbacks, RX flag changes, or ops locking require it. `netif_rx_mode_sync()` can steal queued work and run it inline so user-triggered changes are visible before returning.

## Dependencies
The file depends on `linux/netdevice.h`, `linux/rtnetlink.h`, list/rbtree/RCU primitives, spinlocks, workqueues, and `dev.h`. It calls driver operations (`ndo_set_rx_mode`, `ndo_set_rx_mode_async`), netdevice notifier hooks, promiscuity helpers, netdev reference trackers, RTNL, and address-lock helpers.

## Integration points
It is the implementation behind exported UC/MC/device address APIs used by drivers, layered virtual devices, ioctl/rtnetlink paths, and device open/close handling. It integrates with `dev_api.c` and `dev_ioctl.c` through RX-mode synchronization, with driver `ndo_set_rx_mode*` callbacks, and with KUnit through `EXPORT_SYMBOL_IF_KUNIT()` for snapshot/reconcile/flush helpers.

## Risks
Address list state is counter-based and lock-sensitive. Incorrect `sync_cnt`/`refcount` transitions can leak stale hardware filters or remove filters still needed by users. Direct writes to `dev->dev_addr` break rbtree ordering, which is why `dev_addr_check()` compares against `dev_addr_shadow`. Async RX-mode handling has concurrency risk around user mutations while driver callbacks run; snapshot/reconcile mitigates this but relies on correct locking and cache ownership. Workqueue-held netdev references must be released in the same protected paths that remove queued work.

## Test/build signals
The companion `dev_addr_lists_test.c` KUnit suite exercises primary address changes, add/delete semantics, exclusive UC add, sync/unsync, async snapshot reconciliation, and a slow snapshot benchmark. Export annotations expose selected internals only for KUnit. Build requires core networking and optional KUnit visibility support.
