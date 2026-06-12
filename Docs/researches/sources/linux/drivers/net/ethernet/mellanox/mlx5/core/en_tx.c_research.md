# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_tx.c

## Purpose
This file implements the mlx5e Ethernet transmit data path. It converts SKBs into mlx5 send work queue entries, handles inline headers, checksum/TSO metadata, DMA mapping, MPWQE batching, hardware timestamp bookkeeping, TX completion polling, queue wake/stop behavior, descriptor cleanup, and IPoIB transmit support when enabled.

## Important APIs/Data Structures
- `struct mlx5e_tx_attr` captures per-SKB transmit attributes: byte count, headlen, inline header size, MSS, inline accel segment length, and opcode.
- `struct mlx5e_tx_wqe_attr` captures WQE layout: data segment counts, inline segment counts, accelerator inline segments, and WQEBB usage.
- Main exported/internal entry points are `mlx5e_xmit`, `mlx5e_poll_tx_cq`, `mlx5e_free_txqsq_descs`, `mlx5e_txqsq_wake`, `mlx5e_tx_mpwqe_ensure_complete`, and `mlx5i_sq_xmit` under IPoIB.
- Helper paths include `mlx5e_sq_xmit_prepare`, `mlx5e_sq_calc_wqe_attr`, `mlx5e_txwqe_build_dsegs`, `mlx5e_txwqe_build_eseg_csum`, `mlx5e_sq_xmit_wqe`, and MPWQE session helpers.

## Control Flow
`mlx5e_xmit` selects the send queue from `priv->txq2sq`, starts accelerator handling, computes transmit attributes, and chooses MPWQE or normal WQE posting. The normal WQE path calculates segment counts, fetches a WQE, lets acceleration code finish inline IDs, builds Ethernet/checksum metadata, maps SKB head/frags to DMA data segments, updates WQE info, advances producer counters, applies BQL, and rings the doorbell when needed.

The MPWQE path accepts only linear, non-VLAN, no-inline, no-accelerator SKBs without MACsec offload. It opens or reuses a session with matching Ethernet segment metadata, appends DMA segments and SKBs to FIFOs, and completes/rings the session when full or when BQL requests a doorbell.

`mlx5e_poll_tx_cq` drains completion CQEs, walks completed WQE info records until the CQE counter is reached, unmaps DMA entries, consumes SKBs or FIFO SKBs, handles kTLS resync completions, detects request-error CQEs and queues recovery, updates CQ doorbells and SQ consumer counters, completes BQL accounting, and wakes stopped queues if room and timestamp metadata are available.

## Dependencies
The file depends on kernel SKB, TCP/GSO, VLAN, DMA, BQL, timestamp, and netdev TX queue APIs. It integrates with mlx5 work queues/CQs, Ethernet acceleration modules for TLS/IPsec/PSP/MACsec, PTP metadata, XMIT helper macros from `en/txrx.h`, and optional IPoIB structures.

## Integration Points
- The netdev `ndo_start_xmit` hook points to `mlx5e_xmit`.
- NAPI polling in `en_txrx.c` invokes `mlx5e_poll_tx_cq` for regular and QoS SQs.
- Queue lifecycle code calls `mlx5e_free_txqsq_descs` during teardown/recovery.
- PTP SQ metadata maps SKBs to hardware timestamps and can stop queues when metadata slots are exhausted.
- Acceleration modules may modify WQE metadata or post auxiliary WQEs around the main packet.

## Risks
- DMA mapping error paths must unwind exactly the mappings already pushed to the FIFO and must flush with a NOP to keep queue progress.
- WQE segment-count calculation must stay synchronized with hardware maximum WQEBB limits and inline-header rules.
- MPWQE batching depends on identical Ethernet segment metadata and FIFO ordering; mismatches require session completion before reuse.
- Queue wake logic dereferences `ptpsq` metadata state and SQ recovery flags; incorrect conditions can leave TX stopped or overrun queues.
- Hardware timestamp SKBs are reference-counted and tracked in metadata maps, so ordering barriers are required before tracking indices.

## Test/Build Signals
Build with combinations of TLS, IPsec, PSP, MACsec, PTP, and IPoIB options. Runtime signals include clean TCP/UDP traffic, GSO/TSO traffic, VLAN-tagged traffic, fragmented SKBs, hardware timestamp requests, MPWQE-enabled throughput, CQE error recovery, and no DMA mapping leak reports during forced teardown.
