# Research: sources/linux/net/core/netdev_queues.c

## Purpose
`netdev_queues.c` provides shared helpers for queue DMA-device lookup and queue management capability checks. These helpers support AF_XDP, dmabuf netmem, queue creation, and queue leasing.

## Important APIs/Data Structures
- `netdev_queue_get_dma_dev()` returns the DMA-capable `struct device` for an RX or TX queue.
- `netdev_can_create_queue()` validates that a device is a virtual device with queue creation support.
- `netdev_can_lease_queue()` validates that a device is a present physical lease source with queue management operations.
- `netdev_queue_busy()` rejects queues already used by AF_XDP, RX queue leasing, or memory providers.
- `enum netdev_queue_type` selects RX versus TX behavior.

## Control Flow
DMA lookup first uses the driver's `ndo_queue_get_dma_dev()` when present, otherwise falls back to `dev->dev.parent`. For leased RX queues, `netdev_queue_get_dma_dev()` follows the virtual RX queue's lease to the physical RX queue, locks that physical device, and resolves the physical queue's DMA device. Capability helpers return booleans and set extack messages that user-facing netlink paths can relay.

## Dependencies
The file depends on queue-management callbacks in `struct netdev_queue_mgmt_ops`, RX queue lease helpers from `netdev_rx_queue.c`, and AF_XDP pool lookup through `xsk_get_pool_from_qid()`. It assumes callers hold netdevice ops locks, enforced by `netdev_ops_assert_locked(dev)`.

## Integration Points
`netdev-genl.c` uses these helpers for dmabuf binding and queue creation. `netdev_rx_queue.c` provides the lease and memory-provider state queried here. AF_XDP integration prevents queue reuse when an XSK pool is attached.

## Risks
The DMA-device result is safety-critical for zerocopy and dmabuf paths; returning the wrong physical device for a leased queue would corrupt DMA ownership. The helper returns `NULL` when no valid DMA mask exists, so callers must tolerate unsupported DMA. Busy checks are RX-specific for leasing and memory providers; TX queues only check AF_XDP before being considered usable.

## Test/Build Signals
Useful runtime signals include extack strings from queue-create or bind-rx netlink operations, queue creation refusal on non-virtual devices, AF_XDP busy rejection, and dmabuf binding failures when selected RX queues resolve to different DMA devices.
