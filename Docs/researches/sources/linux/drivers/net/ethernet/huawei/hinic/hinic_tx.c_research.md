# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_tx.c

## Purpose
`hinic_tx.c` implements the logical Tx queue data path for HiNIC. It maps skbs to DMA SGEs, builds SQ WQEs, configures checksum/TSO/tunnel/VLAN offloads, rings SQ doorbells, handles Tx completion interrupts through NAPI, unmaps/free skbs, wakes stopped subqueues, and maintains per-queue Tx statistics.

## Important APIs/Data Structures
Public functions are `hinic_txq_get_stats`, `hinic_lb_xmit_frame`, `hinic_xmit_frame`, `hinic_init_txq`, and `hinic_clean_txq`. Important helpers include `tx_map_skb`, `tx_unmap_skb`, `offload_tso`, `offload_csum`, `hinic_tx_offload`, `free_tx_poll`, and `free_all_tx_skbs`. It uses `struct hinic_txq`, `struct hinic_sq`, `struct hinic_sq_wqe`, `struct hinic_sge`, skb fragment/GSO metadata, and `u64_stats_sync`.

## Control Flow
Transmit maps the skb head and fragments, reserves an SQ WQE, stops and rechecks the netdev subqueue if the ring is full, prepares the WQE, applies offload fields, writes the WQE with skb metadata, and rings the doorbell unless xmit batching continues. On offload or mapping failure it unmaps/returns resources and records drops. Tx IRQ disables MSI-X for PFs and schedules NAPI. NAPI reads hardware CI, validates that complete WQEs are fully consumed, reads full multi-WQEBB WQEs when necessary, retrieves SGEs for DMA unmap, frees skbs, returns WQE space, updates stats, and wakes the subqueue once enough WQEBBs are available.

## Dependencies
It depends on Linux netdevice, DMA, interrupt, skb, IP/TCP/SCTP/IPv6 checksum and header helpers, byteorder, and internal common, hardware interface, WQE/WQ/QP/device, device-private, and Tx headers.

## Integration Points
`hinic_main.c` installs `hinic_xmit_frame` as `ndo_start_xmit` and creates Tx queues with `hinic_init_txq`. QP/SQ helpers provide WQE access, doorbells, CI setup, and SGE extraction. Port feature configuration controls whether offload features are advertised and enabled.

## Risks
Offload parsing mutates skb headers for TSO/checksum setup and rejects payload offsets above hardware limits. Fragment count must not exceed `HINIC_MAX_SQ_BUFDESCS`. Ring-full handling relies on a stop/recheck/wake race pattern. Completion validation compares hardware CI to software CI in bytes, so WQE size bookkeeping must be correct. DMA unmap must mirror the exact mapped fragments.

## Test/Build Signals
Signals include build success, Tx traffic with linear and fragmented skbs, TSO/TSO6/tunneled GSO, checksum offload, VLAN insertion, queue full and wake behavior, Tx timeout diagnostics, NAPI completion cleanup, and leak-free interface close.
