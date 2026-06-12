# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_rx.c

## Purpose
This file implements the HINIC3 RX data path: RX queue object allocation, page-pool backed buffer allocation, RQ WQE/CQE binding, buffer posting through doorbells, packet assembly from SGEs, checksum/VLAN/LRO metadata handling, NAPI delivery, and RX polling.

## Important APIs and Data Structures
Public APIs are `hinic3_alloc_rxqs`, `hinic3_free_rxqs`, `hinic3_alloc_rxqs_res`, `hinic3_free_rxqs_res`, `hinic3_configure_rxqs`, and `hinic3_rx_poll`. Key structures from the header are `hinic3_rxq`, `hinic3_rx_info`, `hinic3_rq_wqe`, `hinic3_rq_cqe`, and `hinic3_dyna_rxq_res`. Local helpers handle page allocation, CQE association, buffer posting, SKB packaging, checksum status, LRO GSO metadata, and per-queue stats reset.

## Control Flow
`hinic3_alloc_rxqs` allocates one software RX queue per maximum QP and initializes queue metadata and stats. `hinic3_alloc_rxqs_res` allocates `rx_info`, coherent CQE arrays, page pools, and initial RX pages for a dynamic queue set. `hinic3_configure_rxqs` attaches dynamic resources to each live RX queue, points it at the matching NIC IO RQ, associates each RQ WQE with a fixed CQE address, and posts buffers with `hinic3_rx_fill_buffers`. During polling, `hinic3_rx_poll` walks CQEs from `cons_idx`, stops when `RXDONE` is absent or budget is exhausted, reads packet length and status after an `rmb`, calls `recv_one_pkt`, clears CQE status, and refills buffers when enough descriptors are consumed.

## Dependencies
The file depends on Linux netdevice, VLAN, GRO, etherdevice, and page_pool APIs. It also relies on HINIC3 NIC device state, NIC IO doorbells, queue page helpers, and RX CQE bit definitions.

## Integration Points
NAPI interrupt code calls `hinic3_rx_poll`. Queue bring-up code calls allocation/configuration functions after NIC IO RQs exist. The netdev feature flags `NETIF_F_RXCSUM` and `NETIF_F_HW_VLAN_CTAG_RX` control checksum and VLAN behavior. LRO metadata becomes SKB GSO metadata before GRO or direct receive.

## Risks
`rq_wqe_buf_set` accepts a length argument but does not program it, implying length is configured elsewhere or fixed by hardware context. SKB allocation failure in `recv_one_pkt` leaves the completed CQE uncleared and may stall until retried. Page ownership is subtle: copied small packets return the page to the pool, while fragmented packets mark the SKB for recycling and clear `rx_info->page`. `num_wqe` is only incremented for LRO packets, so replenish threshold behavior depends on the intended LRO-only accounting.

## Test/Build Signals
Build signals include page_pool and GRO API compatibility. Runtime signals include RX buffer refill doorbells, successful CQE consumption, correct checksum/VLAN flags in received SKBs, GRO delivery, no page_pool leaks, and stable RX under allocation pressure and LRO workloads.
