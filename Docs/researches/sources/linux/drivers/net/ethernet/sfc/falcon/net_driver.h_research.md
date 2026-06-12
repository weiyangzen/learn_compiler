# Research: sources/linux/drivers/net/ethernet/sfc/falcon/net_driver.h

## Purpose
This is the central shared driver header for the EF4 Falcon network driver. It defines driver limits, queue/channel/NIC state structures, PHY and NIC operation tables, feature and flow-control abstractions, MTD partition state, and helper macros for iterating queues and channels.

## Important APIs/Data Structures
Core data structures include `struct ef4_buffer`, `struct ef4_special_buffer`, `struct ef4_tx_buffer`, `struct ef4_tx_queue`, `struct ef4_rx_buffer`, `struct ef4_rx_page_state`, `struct ef4_rx_queue`, `struct ef4_channel`, `struct ef4_msi_context`, `struct ef4_channel_type`, `struct ef4_link_state`, `struct ef4_phy_operations`, `struct ef4_hw_stat_desc`, `union ef4_multicast_hash`, `struct ef4_nic`, `struct ef4_mtd_partition`, and `struct ef4_nic_type`.

Important constants include queue and channel limits (`EF4_MAX_CHANNELS`, `EF4_MAX_TX_QUEUES`), MTU limits, RX/TX buffer flags, interrupt modes, NIC states, flow-control flags, PHY mode flags, multicast hash dimensions, and `EF4_MAX_FRAME_LEN()`. Helpers include channel/queue accessors and iterators, `ef4_link_state_equal()`, `ef4_phy_mode_disabled()`, `ef4_dev_registered()`, `ef4_port_num()`, `ef4_supported_features()`, and TX insert-buffer helpers.

## Control Flow
Most runtime control flow is represented by operation tables and inline accessors. `struct ef4_nic_type` routes device-specific probe, init, reset, statistics, IRQ, queue, event, filter, MTD, MAC, and WoL behavior. `struct ef4_phy_operations` routes PHY probe/init/reconfigure/poll/ethtool/test/module operations. Iteration macros walk active channels, TX queues, RX queues, and possible queues based on fields in `struct ef4_nic` and `struct ef4_channel`.

## Dependencies
The header depends on Linux networking, PCI, ethtool, MDIO, MTD conditionals, NAPI, DMA, workqueues, timers, locks, wait queues, and feature flags. It also depends on EF4 bitfield value types and loopback/reset enum names declared through included driver headers.

## Integration Points
Every Falcon driver source file integrates through this header. Fast paths use TX/RX queue structures, descriptor rings, and channel state. Interrupt setup uses `struct ef4_msi_context` and channel IRQ fields. PHY files implement `struct ef4_phy_operations`. NIC-specific implementation files populate `struct ef4_nic_type`. MTD, filter, stats, queue, and register-dump code use the structures and callbacks defined here.

## Risks
This header defines shared memory layout and concurrency contracts, so field changes can affect fast-path cache behavior, IRQ safety, queue teardown, and feature negotiation. Many fields are protected by different locks (`rtnl_lock`, `mac_lock`, `filter_lock`, `filter_sem`, `stats_lock`, `biu_lock`) and incorrect lock assumptions can race with NAPI, IRQs, or workqueues. Operation-table callbacks must be fully initialized before generic helpers are called. Conditional fields under config options can create build-coverage gaps.

## Test/Build Signals
Successful driver compilation is the main structural signal because many files include this header. Runtime signals include probe/remove, channel allocation, queue traffic, NAPI event processing, interrupt modes, PHY link transitions, ethtool stats/register output, filter operations, and MTD registration. Sparse, lockdep, and config-matrix builds are valuable because the header spans many compile-time options.
