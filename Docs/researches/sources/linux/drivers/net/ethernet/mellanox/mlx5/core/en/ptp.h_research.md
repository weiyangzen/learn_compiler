# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.h

## Purpose
Defines the mlx5e PTP channel data structures, fast-path helpers, metadata queues, and public PTP lifecycle/API declarations.

## Important APIs/Data Structures
Defines `mlx5e_ptp_metadata_fifo`, `mlx5e_ptp_metadata_map`, `mlx5e_ptpsq`, and `mlx5e_ptp`. Constants include PTP channel index, max SQ size, and timestamp CQE timeout. Inline helpers classify skbs for PTP SQ usage and manipulate metadata FIFO/map state.

## Control Flow
TX path calls `mlx5e_use_ptpsq()` to decide if an skb requesting hardware timestamping should use the PTP SQ. PTP SQ code pops metadata from the freelist, tracks it, stores skb in the metadata map, and later returns metadata after timestamp CQ handling. Lifecycle calls open, activate, deactivate, and close channel state.

## Dependencies
Includes `en.h`, `en_stats.h`, `en/txrx.h`, PTP classifier, ktime/time64, and workqueue headers. It depends on skb flow dissection to detect ETH_P_1588 and UDP PTP event traffic.

## Integration Points
Used by normal TX path, PTP channel implementation, RX flow steering, stats, and health reporting. The skb timestamp callback API bridges CQE timestamp collection to `skb_tstamp_tx()`.

## Risks
The inline `mlx5e_ptpsq_metadata_freelist_empty()` treats a null `ptpsq` as not empty, matching call-site expectations but surprising at the API boundary. Metadata counters are u8-indexed through masks, so sizes must remain powers of two.

## Test/Build Signals
Compile requires PTP classifier support and mlx5e TX/RX structs. Runtime validation includes skb classification for raw PTP and UDP PTP packets plus metadata FIFO wraparound.
