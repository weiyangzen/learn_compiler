# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_packet.c

## Purpose
Handles CPU-port packet extraction and injection for Sparx5. It parses incoming IFH metadata, builds SKBs for Linux RX, constructs IFH metadata for TX, and supports both manual injection and FDMA-based transmit.

## Important APIs/Data Structures
Key APIs are `sparx5_xtr_flush()`, `sparx5_ifh_parse()`, `sparx5_port_xmit_impl()`, `sparx5_manual_injection_mode()`, `sparx5_xtr_handler()`, and `sparx5_port_inj_timer_setup()`. It uses `struct frame_info` for parsed source port and timestamp, `struct sk_buff`, per-port `inj_timer`, and `SPARX5_SKB_CB()` for PTP transmit metadata.

## Control Flow
The extraction IRQ loops while `QS_XTR_DATA_PRESENT` indicates queued frames, reads the IFH, maps `src_port` to a `sparx5_port`, allocates an SKB, then reads data words until EOF, PRUNED, or ABORT markers. Valid packets receive offload forward marks for bridged ports, RX timestamping, protocol setup, stats, and `netif_rx()`. TX builds an IFH, optionally asks PTP for rewrite operation and timestamp ID, serializes through `tx_lock`, then uses FDMA or manual `sparx5_inject()`.

## Dependencies
Depends on queue system registers `QS_XTR_*` and `QS_INJ_*`, ASM/DSM CPU-port configuration, PTP helpers, IFH setters from `sparx5_netdev.c`, and variant operations `ops->fdma_xmit`.

## Integration Points
Registered as `.ndo_start_xmit` through `sparx5_netdev.c`. RX timestamping integrates with `sparx5_ptp_rxtstamp()`. Manual injection setup is part of device initialization outside this file. The hrtimer wakes stopped queues after injection watermark handling.

## Risks
Extraction assumes status word placement and correct byte-swap mode. Bad IFH parsing can attribute traffic to inactive ports and flush the extraction group. Manual injection must handle TX SKB ownership carefully, especially two-step PTP SKBs that are released after timestamp completion.

## Test/Build Signals
Runtime signals include RX/TX counters, `netdev_err()` discard logs for abort/pruned frames, injection watermark rate-limited errors, queue stop/wake behavior, and PTP TX timestamp completion. Build checks cover FDMA/manual TX return handling and hrtimer callback signatures.
