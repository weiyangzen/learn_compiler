# Research: sources/linux/drivers/net/ethernet/intel/igc/igc.h

## Purpose
This is the main private header for the `igc` driver. It defines queue limits, TSN/PTP/XDP/filtering capabilities, Tx/Rx rings, adapter state, statistics structures, feature flags, descriptor helper macros, inline utility functions, and cross-file prototypes used by the I225/I226 driver.

## Important APIs/Data Structures
Major data structures include `struct igc_tx_buffer`, `struct igc_tx_timestamp_request`, `struct igc_inline_rx_tstamps`, `struct igc_ring_container`, `struct igc_ring`, `struct igc_adapter`, `struct igc_rx_buffer`, `struct igc_xdp_buff`, `struct igc_metadata_request`, `struct igc_q_vector`, `struct igc_nfc_filter`, `struct igc_nfc_rule`, and `struct igc_flex_filter`.

Important inline helpers include `igc_rss_type`, `igc_test_staterr`, `igc_desc_unused`, `igc_get_phy_info`, `igc_reset_phy`, `txring_txq`, `igc_rx_bufsz`, `igc_rx_pg_order`, and `igc_read_phy_reg`. The file declares entry points for open/close/up/down/reset, queue resource management, RSS, XSK wakeup, stats, PTP, NFC filters, LED setup, and descriptor flush.

## Control Flow
The header itself has no runtime control flow, but it defines the state and helper decisions used throughout the driver. Ring buffer sizing depends on page size and ring flags. Descriptor availability uses `next_to_clean`/`next_to_use`. PHY helper calls are conditional on operation pointers. Adapter fields coordinate watchdog, reset, DMA error, PTP, PTM, TSN Qbv/Qav/preemption, XDP, RSS, NFC, and LED subsystems.

## Dependencies
It includes kernel PCI, netdevice, ethtool, PTP, timecounter, timestamping, hrtimer, SCTP, bitfield, XDP, and local `igc_hw.h` definitions. Descriptor types used by ring macros come from `igc_base.h` through the broader driver include graph.

## Integration Points
Nearly every `igc` source file includes this header to share adapter and ring definitions. `igc_base.c` consumes `struct igc_hw` and `struct igc_info` definitions from the hardware layer while exporting base info referenced by higher-level probe code. PTP, XDP, TSN, ethtool, diagnostics, dump, and main netdev code all exchange state through `struct igc_adapter` and `struct igc_ring`.

## Risks
This header is a high-blast-radius contract. Field changes affect many modules and can break interrupt/NAPI/RSS/PTP/TSN/XDP coordination. Several flags share bit positions for different contexts, such as PTP/WOL-related flags, so usage must remain context-aware. Ring buffer size helpers depend on page-size conditionals and timestamp header length; wrong calculations can corrupt Rx buffer handling. The adapter contains multiple locks with distinct responsibilities, so new code must use the correct lock for PTP, PTM, NFC, LEDs, stats, and Qbv state.

## Test/Build Signals
Build signals include successful compilation of all `igc-y` objects using this shared header. Runtime signals include multi-queue Tx/Rx traffic, RSS distribution, XDP/AF_XDP, PTP timestamping, TSN configuration, NFC rules, stats updates, MTU changes, and optional LED registration.
