# Research: sources/linux/drivers/net/ethernet/sfc/net_driver.h

## Purpose
This is the central SFC net driver type and constant header. It defines queue limits, buffer geometry, NIC/channel/TX/RX state, filter/RSS/RFS metadata, MTD partition descriptors, the `struct efx_nic_type` hardware operation table, and inline helpers used across the driver.

## Important APIs/Data Structures
- Queue and buffer constants define maximum channels, TX/RX queues, MTU bounds, RX user buffer size, XDP headroom/tailroom, and frame padding.
- `struct efx_buffer`, `struct efx_tx_buffer`, `struct efx_tx_queue`, `struct efx_rx_buffer`, `struct efx_rx_queue`, and `struct efx_channel` model DMA rings, packet buffers, event queues, NAPI state, statistics, XDP, and PTP sync-event state.
- `struct efx_link_state`, `enum efx_phy_mode`, `enum efx_int_mode`, and `enum nic_state` represent link, PHY power, interrupt mode, and lifecycle state.
- RSS/RFS/filter support is represented by `struct efx_rss_context_priv`, `struct efx_arfs_rule`, and `struct efx_async_filter_insertion`.
- `struct efx_nic` aggregates PCI/netdev objects, locks, resource dimensions, channel arrays, feature flags, link/PHY/MAC state, MCDI/PTP/TC/devlink state, and runtime counters.
- `struct efx_nic_type` is the hardware abstraction table for probe, reset, DMA queues, interrupts, MCDI transport, filters, MTD, PTP, RSS, TX, RX, stats, and device constants.

## Control Flow
The header provides inline dispatchers rather than standalone algorithms. Calls such as `efx_channel_get_rx_queue()`, `efx_for_each_channel()`, `efx_rx_buffer()`, and `efx_supported_features()` encode how the rest of the driver traverses or interprets state. NIC operations generally flow through `efx->type` callbacks, allowing common code to call hardware-specific implementations.

## Dependencies
This header depends on Linux networking, PCI/DMA, ethtool, XDP, NAPI, MTD, devlink, synchronization primitives, and SFC-specific bitfield/filter/MCDI/PTP declarations. Many dependent C files include it as their primary shared contract.

## Integration Points
Nearly every SFC source file integrates through this header. RX/TX code uses queue structs and helper accessors, MCDI code uses `struct efx_nic` and `struct efx_nic_type` callbacks, PTP uses channel sync-event fields, MTD uses `struct efx_mtd_partition`, and NIC-family files populate `struct efx_nic_type`.

## Risks
Because this header defines shared layout and callback contracts, small changes have broad ABI-within-driver impact. Cacheline grouping in queue structs is performance-sensitive. Inline helper assumptions, such as valid channel indices and RX queue presence, are guarded mostly by debug warnings. Feature, queue, and state fields must be kept consistent across probe, reset, datapath, and teardown paths.

## Test/Build Signals
The main build signal is successful compilation of the whole SFC driver after any type or callback change. Runtime signals include probe/reset, channel setup, TX/RX traffic, XDP, RSS/RFS, PTP, MTD, ethtool stats, and teardown, because all of those paths consume the shared contracts in this header.
