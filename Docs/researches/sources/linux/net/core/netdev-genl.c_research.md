# Research: sources/linux/net/core/netdev-genl.c

## Purpose
`netdev-genl.c` implements the generic-netlink control plane for core netdevice state. It exposes devices, NAPI instances, RX/TX queues, queue statistics, dmabuf bindings, queue leasing, and per-socket dmabuf cleanup through the generated `netdev_nl_family`.

## Important APIs/Data Structures
- `struct netdev_nl_dump_ctx` carries dump cursor state for ifindex, RX queue, TX queue, and NAPI id.
- `netdev_nl_dev_get_doit()` and `netdev_nl_dev_get_dumpit()` report XDP, XDP metadata, XSK metadata, and zerocopy segment capabilities.
- `netdev_nl_napi_get_doit()`, `netdev_nl_napi_get_dumpit()`, and `netdev_nl_napi_set_doit()` expose and update NAPI threaded/defer/GRO/IRQ-suspend settings.
- `netdev_nl_queue_get_doit()` and `netdev_nl_queue_get_dumpit()` expose queue ids, queue type, NAPI ids, queue leases, memory provider state, and AF_XDP attachment.
- `netdev_stat_queue_sum()` is exported for drivers to fold disabled queue stats into base stats.
- `netdev_nl_bind_rx_doit()` and `netdev_nl_bind_tx_doit()` bind user dmabufs to RX or TX netmem paths.
- `netdev_nl_queue_create_doit()` creates a virtual RX queue and leases it from a physical RX queue.
- `netdev_nl_sock_priv_init()` and `netdev_nl_sock_priv_destroy()` manage per-netlink-socket dmabuf binding ownership.

## Control Flow
Device, NAPI, queue, and qstats requests parse required attributes, lock the target netdevice, fill a generic-netlink response, and either reply to a `doit` request or continue a dump from `netdev_nl_dump_ctx`. NAPI dumps rely on sorted descending NAPI ids for continuation. Queue dumps walk RX queues then TX queues and reset per-device cursors between devices.

Queue stats flow through driver `stat_ops`: either base stats are read and summed with live queue stats, or per-queue stats are emitted when the requested scope is `NETDEV_QSTATS_SCOPE_QUEUE`. Unknown counters use `NETDEV_STAT_NOT_SET` (`~0ULL`) and are suppressed.

Dmabuf RX binding reads an RX queue bitmap from nested queue attributes, verifies all selected queues share one DMA device, creates a `net_devmem_dmabuf_binding`, and binds it to each selected queue. TX binding checks `netmem_tx`, selects the TX DMA device, and binds the dmabuf for `DMA_TO_DEVICE`. Queue creation validates virtual-device creation, resolves the lease device possibly through a peer netns id, locks virtual then physical devices, rejects busy or cross-physical-device lease cases, calls the driver's `ndo_queue_create()`, and links the virtual and physical RX queues.

## Dependencies
This file depends on generated netlink definitions from `netdev-genl-gen.h`, netdevice locking helpers, NAPI accessors, XDP/XSK feature fields, queue-management helpers from `netdev_queues.c` and `netdev_rx_queue.c`, page-pool memory provider callbacks, and devmem dmabuf helpers from `"devmem.h"`.

## Integration Points
The file is registered by `netdev_genl_init()` using `subsys_initcall()`, after registering a netdevice notifier. The notifier publishes netdev add/delete/change multicast events. Queue leasing integrates with `netdev_rx_queue_lease()`, queue busy checks, and virtual-device queue-management ops. Dmabuf bindings are tied to the generic-netlink socket lifetime through `netdev_nl_sock_priv_destroy()`.

## Risks
The main risks are lock ordering and lifetime handling: queue creation intentionally locks virtual before physical devices, dmabuf bind paths nest per-socket and netdev locks, and queue fill paths may temporarily lock a leased physical device. Dump cursors must be maintained carefully or user dumps can skip or repeat queues/NAPI ids. Attribute nesting errors use `NL_SET_BAD_ATTR()` and extack messages, so incomplete validation would become a user-visible ABI issue. Dmabuf RX binding has partial-failure cleanup requirements because several queues can be bound after one binding object is created.

## Test/Build Signals
Build coverage comes from `CONFIG_NETDEV_NETLINK`-style generated family integration and dependencies on XDP, XSK, and page-pool headers. Runtime signals include generic-netlink `dev`, `napi`, `queue`, `qstats`, `bind-rx`, `bind-tx`, and `queue-create` operations, multicast notifications for device changes, extack messages on invalid queue/device attributes, and successful cleanup when a netlink socket with dmabuf bindings closes.
