# Research: sources/linux/drivers/net/ethernet/google/gve/gve.h

## Purpose
`gve.h` is the central private header for the Google Virtual Ethernet driver. It defines device IDs, feature constants, queue formats, Tx/Rx ring state for GQI and DQO modes, notification blocks, queue configuration, flow/RSS/PTP state, the main `struct gve_priv`, state-bit helpers, queue helper inlines, and cross-file function prototypes.

## Important APIs/Data Structures
- Device/build constants include `PCI_VENDOR_ID_GOOGLE`, `PCI_DEV_ID_GVNIC`, `GVE_REGISTER_BAR`, `GVE_DOORBELL_BAR`, `GVE_MIN_MSIX`, queue/ring defaults, RSS sizes, PTYPE count, and DQO buffer sizing.
- Rx structures include `gve_rx_desc_queue`, `gve_rx_slot_page_info`, `gve_queue_page_list`, `gve_rx_data_queue`, `gve_rx_buf_queue_dqo`, `gve_rx_compl_queue_dqo`, `gve_rx_buf_state_dqo`, `gve_rx_ctx`, `gve_rx_cnts`, and `gve_rx_ring`.
- Tx structures include `gve_tx_iovec`, `gve_tx_buffer_state`, `gve_tx_fifo`, `gve_tx_pending_packet_dqo`, and `gve_tx_ring`.
- Interrupt and config structures include `gve_notify_block`, `gve_rx_queue_config`, `gve_tx_queue_config`, `gve_qpl_config`, and `gve_irq_db`.
- Feature/control structs include `gve_ptype_lut`, `gve_flow_rule`, `gve_flow_rules_cache`, `gve_rss_config`, `gve_ptp`, and `gve_priv`.
- Inline helpers manage service/state bits, doorbell address lookup, notification-block index mapping, QPL id ranges, queue-format tests, XDP TX support, and clock-enabled checks.
- Prototypes cover allocation, qpls, Tx/Rx, DQO buffer management, reset/config adjustment, flow rules, RSS, PTP, report stats, and ethtool integration.

## Control Flow
The header encodes no full runtime algorithm, but it defines how other files branch. Queue-format helpers split GQI vs DQO and QPL vs raw-addressing paths. State-bit helpers centralize service reset/report flags and resource readiness flags. Notification index helpers split Tx and Rx queues across the notification block array. QPL helper functions assign Tx QPL ids first and Rx QPL ids after `tx_cfg.max_queues`, which is part of admin queue creation and page-list registration.

## Dependencies
- Kernel DMA, DMA pool, ethtool netlink, netdevice, timestamping, PCI, PTP, `u64_stats_sync`, page pool, and XDP APIs.
- Descriptor ABI headers `gve_desc.h` and `gve_desc_dqo.h`.
- Admin queue types are referenced indirectly by flow cache sizes and prototypes in companion headers.
- Optional PTP functions depend on `CONFIG_PTP_1588_CLOCK`.

## Integration Points
- All major gve implementation files include this header to share `struct gve_priv` and queue layouts.
- `gve_adminq.c` reads queue format, ring fields, QPL ids, descriptor counts, feature fields, RSS/flow/PTP state, and admin counters from these structures.
- Tx/Rx files operate on `gve_tx_ring` and `gve_rx_ring`.
- EtHTool and flow-rule files use queue configuration, RSS, flow cache, and stats fields.
- Main probe/reset code owns `gve_priv` resource lifecycle and state flags.

## Risks
- `struct gve_priv` is a broad cross-module contract; small field changes can break many files.
- GQI and DQO share unions inside ring structures, so callers must gate access with the correct queue-format helper.
- Queue and QPL id calculations rely on max queue counts, not just active queue counts.
- Bit numbers start at 1 for several state enums except ethtool flags; code must use the helpers rather than assuming dense zero-based flags.
- Cacheline comments in ring structures indicate performance-sensitive layout.
- Optional PTP stubs must remain ABI-compatible with real implementations.

## Test/Build Signals
- Full gve build should compile all objects listed in the makefile against this header.
- Config tests should include `CONFIG_PTP_1588_CLOCK` on and off.
- Runtime tests should cover GQI/DQO and RDA/QPL queue formats, XDP support differences, RSS/flow steering, PTP timestamp support, reset, and queue adjustment.
- Sparse or compiler warnings are useful for union misuse and endian type mistakes.
