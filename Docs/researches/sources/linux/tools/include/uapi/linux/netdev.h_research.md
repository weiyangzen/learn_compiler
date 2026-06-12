# Research: sources/linux/tools/include/uapi/linux/netdev.h

## Purpose

`netdev.h` is a generated Generic Netlink UAPI header for the `netdev` family. It exposes device, page-pool, NAPI, queue, qstats, DMA-buf, lease, XDP, and AF_XDP related attributes and commands.

## Important APIs and Data Structures

The header defines `NETDEV_FAMILY_NAME` and `NETDEV_FAMILY_VERSION`, then enums for `netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`, `netdev_queue_type`, `netdev_qstats_scope`, and `netdev_napi_threaded`. Attribute enums include `NETDEV_A_DEV_*`, `NETDEV_A_PAGE_POOL_*`, `NETDEV_A_PAGE_POOL_STATS_*`, `NETDEV_A_NAPI_*`, `NETDEV_A_QUEUE_*`, `NETDEV_A_QSTATS_*`, `NETDEV_A_LEASE_*`, and `NETDEV_A_DMABUF_*`. Commands include `NETDEV_CMD_DEV_GET`, page-pool notifications, queue/NAPI/qstats queries, bind RX/TX, NAPI set, and queue create.

## Control Flow

Userspace discovers the generic netlink family, sends `NETDEV_CMD_*` requests with the required attributes, and receives nested attributes or multicast notifications on `mgmt` and `page-pool` groups.

## Dependencies

The header is self-contained in this subset and documents that it is generated from `Documentation/netlink/specs/netdev.yaml`.

## Integration Points

It integrates netdev feature discovery with XDP, AF_XDP zero-copy/offloads, page-pool monitoring, queue statistics, NAPI configuration, and DMA-buf queue binding.

## Risks

Because this is generated UAPI, manual edits would drift from the YAML spec. Attribute IDs have sparse ranges for stats, so parsers must not assume dense numbering. Feature bitmasks require mask validation.

## Test and Build Signals

Signals include YNL regeneration, generic netlink family discovery, device and page-pool dump tests, multicast notification parsing, and qstats/NAPI/queue command compatibility tests.
