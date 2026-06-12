# Research: sources/linux/net/core/dev.h

## Purpose
`dev.h` is a private net/core coordination header for netdevice internals that are shared across implementation files but intentionally not exposed as public networking API. It declares helpers for locked netdevice lookup, device address lifecycle, RX mode synchronization, queue/memory-provider management, netdevice naming and configuration changes, NAPI tuning, XDP debug checks, hardware timestamp validation, and a small receive-flow-limit data structure.

## Important APIs/data structures
- `struct sd_flow_limit` stores RCU-protected flow-limit history, bucket metadata, and a flexible bucket array sized by users of the flow-limit table.
- Scoped cleanup helpers `DEFINE_FREE(netdev_unlock, ...)` and `DEFINE_FREE(netdev_unlock_ops_compat, ...)` back the `for_each_netdev_lock*_scoped()` iteration macros.
- Address-list APIs include `dev_addr_init()`, `dev_addr_flush()`, `dev_addr_check()`, `__hw_addr_flush()`, `__dev_set_rx_mode()`, `netif_rx_mode_clean()`, and `netif_rx_mode_sync()`.
- Management declarations cover names, alternate names, MTU, carrier, proto-down state, TX queue length, XDP FD changes, promiscuity, notifier dispatch, and unregister notification.
- Inline setters such as `netif_set_gso_max_size()`, `netif_set_gro_max_size()`, and the NAPI timeout/defer/threaded helpers use `READ_ONCE()` and `WRITE_ONCE()` for lockless readers.

## Control flow
This header does not implement a standalone runtime flow. It defines the contracts that other net/core files follow: callers acquire locked devices using the declared lookup helpers, mutate settings through `netif_*` or `dev_*` implementations, and synchronize device-visible RX mode through `__dev_set_rx_mode()` or `netif_rx_mode_sync()`. Inline helpers update netdevice-level defaults and then propagate values across existing NAPI instances and stored queue config slots.

## Dependencies
It depends on core kernel and networking headers: `linux/cleanup.h`, `linux/types.h`, `linux/rwsem.h`, `linux/netdevice.h`, and `net/netdev_lock.h`. Many declarations depend on structures supplied by other networking subsystems, including `struct net`, `struct netlink_ext_ack`, `struct netdev_queue_config`, `struct cpumask`, `struct pp_memory_provider_params`, and hardware timestamp config types.

## Integration points
The file is included by implementation files such as `dev_addr_lists.c`, `dev_api.c`, and `dev_ioctl.c`. It connects user-facing wrappers, rtnetlink/ioctl entry points, driver ops locking, NAPI configuration, memory-provider queue leasing, hardware timestamp helpers, and address-list synchronization without requiring those internals in public headers.

## Risks
The header carries concurrency-sensitive contracts: many helpers assume RTNL, netdev ops locks, RCU, or lockless `READ_ONCE()`/`WRITE_ONCE()` pairing. Misusing the scoped iteration macros or calling RX-mode/address helpers without their expected locks can race device unregister, address list mutation, or driver callbacks. Inline setters update both live NAPI objects and persisted queue config, so partial callers could leave future queue creation inconsistent if bypassed.

## Test/build signals
Build coverage is controlled by networking config options such as `CONFIG_PROC_FS`, `CONFIG_NET_SHAPER`, `CONFIG_DEBUG_NET`, and `CONFIG_BPF_SYSCALL`. This header itself has no tests, but several declarations are exercised by the KUnit file `dev_addr_lists_test.c` and by implementation exports in the listed source files.
