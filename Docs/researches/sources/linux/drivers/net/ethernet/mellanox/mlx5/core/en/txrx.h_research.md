# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/txrx.h

## Purpose
Provides shared inline helpers, constants, small structures, and function declarations for the mlx5e TX/RX datapath. It covers WQE sizing, CQ/RQ/SQ operations, DMA bookkeeping, NOP padding, software parser fields, checksum setup, stop-room calculations, and descriptor cleanup APIs.

## Important APIs/Data Structures
Important constants include max TX inline/IPsec WQE sizes, `MLX5E_MAX_TX_WQEBBS`, RX error CQE detection, KSM UMR sizing, and stop-room helpers. `enum mlx5e_icosq_wqe_type` classifies internal control SQ WQEs.

`struct mlx5e_xmit_data` and `struct mlx5e_xmit_data_frags` represent linear and fragmented transmit payloads. `struct mlx5e_tx_wqe_info` and `struct mlx5e_icosq_wqe_info` describe posted TX and internal control WQEs. `struct mlx5e_swp_spec` describes software parser protocol state.

Inline helpers fetch/zero WQEs, post NOPs, compute next producer indexes without crossing page boundaries, ring doorbells with memory barriers, arm CQs, push/pop SKB and DMA FIFOs, unmap TX DMA, reset RQs, dump error CQEs, read RQ sizes/heads/counters, set software parser offsets, and compute stop room.

## Control Flow
Transmit paths use the WQE sizing constants to reserve room, call next-PI helpers to avoid WQEs crossing page boundaries, fill descriptors, push DMA/SKB bookkeeping, and notify hardware with ordered doorbell writes. Completion paths pop FIFO entries and unmap DMA. RX paths use RQ helper accessors and CQ declarations to poll and replenish descriptors. Software parser helpers write WQE Ethernet segment offsets and checksum hints before transmission.

## Dependencies
Depends on mlx5e core structures from `en.h`, indirect call wrappers, TCP/IP checksum helpers, page-pool/netmem DMA APIs, CQ/WQ primitives, and hardware WQE/CQE layouts.

## Integration Points
Included by TX, RX, XDP, trap, TLS, and control-SQ implementations. `xdp.c` uses WQE posting, stop-room, doorbell, DMA, and error-CQE helpers. `trap.c` uses RX poll and CQ arm declarations. Normal TX/RX code provides the declared functions.

## Risks
Most helpers are datapath-critical and rely on exact memory ordering: WQE contents must be visible before doorbells, CQ space before rearming, and DMA mappings before device access. Stop-room math prevents page-boundary WQE splits; incorrect sizing can corrupt queues. Inline checksum/parser offsets assume valid SKB header offsets and protocol metadata.

## Test/Build Signals
Build coverage spans many mlx5e datapath files. Runtime signals include TX/RX traffic under fragmented SKBs, GSO, VLAN, IPsec, tunnel checksum offload, XDP, internal control-SQ UMRs, CQ error dumps, and queue full/stop-room behavior.
