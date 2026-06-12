# Research: sources/linux/net/core/netdev_rx_queue.c

## Purpose
`netdev_rx_queue.c` manages RX queue leasing and memory-provider binding. It lets a virtual RX queue lease a physical RX queue and lets memory providers be installed on RX queues through a validated hardware queue reconfiguration transaction.

## Important APIs/Data Structures
- `netdev_rx_queue_lease()` and `netdev_rx_queue_unlease()` link or unlink two `struct netdev_rx_queue` objects.
- `netif_rxq_is_leased()`, `netif_is_queue_leasee()`, and `__netif_get_rx_queue_lease()` inspect and traverse queue leases.
- `netif_rxq_has_unreadable_mp()` and `netif_rxq_has_mp()` report memory-provider attachment.
- `netdev_rx_queue_restart()` restarts a queue using its current effective config.
- `netif_mp_open_rxq()` installs memory-provider parameters on an RX queue.
- `netif_mp_close_rxq()` removes memory-provider parameters and reconfigures the queue.
- `__netif_mp_uninstall_rxq()` calls memory-provider uninstall callbacks.
- `netif_rxq_cleanup_unlease()` clears memory-provider state when a lease is torn down.

## Control Flow
Lease setup asserts both devices are locked, holds the physical source device, and writes reciprocal `lease` pointers. Unlease calls memory-provider cleanup first, clears both pointers, and drops the device reference.

Memory-provider open validates device support, TCP data split configuration, absence of XDP programs, supported page-size overrides, and that the queue is not already bound or used by AF_XDP. It snapshots the old queue config, temporarily writes `rxq->mp_params`, validates the new effective config, and calls `netdev_rx_queue_reconfig()`. Reconfiguration allocates new and old driver queue memory, allocates the new queue resources, checks that matching page pools exist for the provider binding, stops and starts the queue if the device is running, and frees old resources. On start failure it attempts to restart the old queue and warns if recovery fails.

## Dependencies
The file depends on netdevice locking, queue-management ops (`ndo_queue_stop`, `ndo_queue_mem_free`, `ndo_queue_mem_alloc`, `ndo_queue_start`), queue config helpers from `netdev_config.c`, page-pool memory-provider validation from `page_pool_user.c`, and XDP/AF_XDP state.

## Integration Points
`netdev-genl.c` creates RX queue leases and uses lease traversal for queue reporting and dmabuf binding. Page-pool creation uses RX queue `mp_params` when `PP_FLAG_ALLOW_UNREADABLE_NETMEM` is set. Memory-provider uninstall callbacks are invoked when leased queues disappear.

## Risks
The reconfiguration path has a high recovery burden: it mutates queue state around driver stop/start callbacks and must avoid leaking either old or new queue memory. Lease direction is inferred from `dev->dev.parent`, so virtual/physical classification must remain consistent. Memory-provider state is installed before validation and must be cleared on every failure path. Closing a provider after device unregister must tolerate already-cleared state.

## Test/Build Signals
Build signals include `EXPORT_SYMBOL_NS_GPL(netdev_rx_queue_restart, "NETDEV_INTERNAL")` and `EXPORT_SYMBOL(netif_rxq_has_unreadable_mp)`. Runtime signals include netlink extack errors for data-split, XDP, AF_XDP, unsupported page size, busy queue, and range failures, plus WARNs from failed old-queue recovery or mismatched close parameters.
