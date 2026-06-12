# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_tx.h

## Purpose
`hinic_tx.h` declares the logical Tx queue interface and per-queue statistics for the HiNIC netdev driver. It is the boundary between `hinic_main.c` and the Tx data-path implementation.

## Important APIs/Data Structures
`struct hinic_txq_stats` records packets, bytes, busy returns, wake events, dropped packets, large-fragment-count packets, and a `u64_stats_sync` sequence counter. `struct hinic_txq` binds a Linux netdev, hardware SQ, stats, SGE arrays for mapping and freeing, IRQ name, and NAPI object. Public APIs are `hinic_txq_get_stats`, `hinic_lb_xmit_frame`, `hinic_xmit_frame`, `hinic_init_txq`, and `hinic_clean_txq`.

## Control Flow
This header defines the Tx queue lifecycle: create a logical queue from a hardware SQ and netdev, transmit skbs through normal or loopback-specific xmit functions, read stats, and clean the queue during teardown. IRQ and NAPI fields in `struct hinic_txq` allow the implementation to free completed descriptors asynchronously.

## Dependencies
It includes Linux type, netdevice, skb, and u64 stats headers. Internal dependencies are `hinic_common.h` for SGEs and `hinic_hw_qp.h` for `struct hinic_sq`.

## Integration Points
`hinic_main.c` allocates arrays of `struct hinic_txq`, calls init/cleanup for each queue, aggregates stats, and assigns `hinic_xmit_frame` to netdev operations. Hardware SQ helpers use the SGE arrays declared here to prepare and free descriptors.

## Risks
`max_sges`, `sges`, and `free_sges` must be kept in sync with hardware WQE limits. Stats are updated from Tx and NAPI contexts, so callers must use `hinic_txq_get_stats` rather than reading fields directly. The loopback transmit entry point shares much of the normal Tx machinery but intentionally bypasses normal offload setup.

## Test/Build Signals
Build signals include successful linkage between main and Tx source. Runtime signals include packet transmit, queue stop/wake accounting, drop/busy counters under pressure, loopback transmit tests, and teardown without outstanding DMA mappings.
