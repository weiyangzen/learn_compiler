# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_common.h

## Purpose
Defines the shared HIBMCGE state model, constants, queue/buffer structures, hardware spec cache, IRQ descriptors, MAC/PHY state, filters, user settings, statistics, and private driver object.

## Important APIs/Data Structures
Key types are `enum hbg_dir`, `enum hbg_tx_state`, `enum hbg_nic_state`, `enum hbg_reset_type`, `struct hbg_buffer`, `struct hbg_ring`, `enum hbg_hw_event_type`, `struct hbg_dev_specs`, `struct hbg_irq_info`, `struct hbg_vector`, `struct hbg_mac`, `struct hbg_mac_filter`, `struct hbg_user_def`, `struct hbg_stats`, and `struct hbg_priv`.

## Control Flow
This header has no executable flow. It establishes the shared fields that runtime modules mutate: rings track producer/consumer indexes, IRQ vectors track handler tables and counters, `state` bits coordinate reset/event/link-fix work, and `stats` accumulates descriptor and hardware counters.

## Dependencies
Includes kernel ethtool, netdevice, PCI, page-pool helpers, and `hbg_reg.h`.

## Integration Points
Included by nearly every HIBMCGE C file. It is the contract between PCI lifecycle, hardware register access, MDIO/PHY, IRQ, TX/RX, diagnostics, ethtool, debugfs, and reset handling.

## Risks
Structure layout changes affect all modules and DMA-adjacent state. `HBG_PACKET_HEAD_SIZE` and queue constants must match hardware descriptor layout. State-bit semantics must remain consistent across workqueue, IRQ, and netdev paths.

## Test/Build Signals
Build success across all HIBMCGE objects is the primary signal. Runtime signals include coherent debugfs state, stable reset transitions, and stats fields updating from both software and register sources.
