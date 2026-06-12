# Research: sources/linux/include/net/netdev_rx_queue.h

## Purpose
This header defines receive-queue objects and APIs for queue indexing, restart, and queue leasing.

## Important APIs and Data Structures
`struct netdev_rx_queue` stores the owning `net_device`, optional sysfs kobject, XDP RXQ info, queue index, RPS map/table when enabled, and optional memory-provider parameters. It also defines `rx_queue_attribute`, helpers to recover an RX queue from an XDP RXQ or get the queue index, `enum netif_lease_dir`, and APIs to get/restart/lease/unlease RX queues.

## Control Flow
Drivers/core code access RX queue state by index, expose queue attributes through sysfs, associate XDP RXQ metadata, and can lease queue properties from one queue to another for RX or TX direction as supported.

## Dependencies
It depends on netdevice internals, kobject/sysfs, XDP RXQ info, optional RPS, and optional memory-provider/page-pool configuration.

## Integration Points
It integrates RX queue state with XDP, sysfs queue attributes, RPS, memory providers, and queue restart/lease management.

## Risks
Queue index and lifetime must remain consistent while XDP and sysfs users hold references. Restart/lease operations must not race active NAPI/RX processing or memory-provider changes.

## Test and Build Signals
Build signals include configurations with XDP, RPS, and memory-provider options. Runtime signals include correct queue index reporting, XDP RXQ association, RX queue restart success, and lease/unlease cleanup.
