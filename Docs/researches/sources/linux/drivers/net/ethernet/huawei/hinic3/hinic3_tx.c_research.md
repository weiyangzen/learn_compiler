# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_tx.c

## Purpose
This file implements the HINIC3 TX data path: TX queue allocation, SKB DMA mapping, checksum/TSO/UFO/VLAN offload descriptor construction, compact versus extended SQ WQE selection, queue flow control, doorbell posting, TX queue flushing, dynamic TX resources, and completion polling.

## Important APIs and Data Structures
Public APIs are `hinic3_alloc_txqs`, `hinic3_free_txqs`, `hinic3_alloc_txqs_res`, `hinic3_free_txqs_res`, `hinic3_configure_txqs`, `hinic3_xmit_frame`, `hinic3_tx_poll`, and `hinic3_flush_txqs`. Important local helpers include `hinic3_tx_map_skb`, `hinic3_tx_unmap_skb`, `hinic3_tx_csum`, `hinic3_tso`, `hinic3_tx_offload`, `hinic3_set_wqe_combo`, and `hinic3_prepare_sq_ctrl`. It uses `hinic3_sq_wqe_desc`, `hinic3_sq_task`, `hinic3_sq_wqe_combo`, `hinic3_tx_info`, and `hinic3_dma_info`.

## Control Flow
`hinic3_xmit_frame` validates carrier and queue mapping, then delegates to `hinic3_send_one_skb`. The send path pads short SKBs, estimates required WQEBBs, applies flow control if free WQEBBs are low, builds offload metadata, snapshots WQ state for rollback, allocates WQEBBs, maps SKB fragments, updates subqueue accounting, writes descriptor control, and rings the SQ doorbell. Completion polling reads hardware CI, walks software CI through completed WQEs using each `tx_info->wqebb_cnt`, unmaps DMA, consumes SKBs, advances WQ consumer index, and wakes the subqueue when enough WQEBBs are free. Flush forces hardware packet drop until SQ PI equals hardware CI.

## Dependencies
The file depends on Linux VLAN, iopoll, IPv6, checksum, netdev queue, DMA mapping, and SKB GSO APIs. It uses HINIC3 NIC config, NIC IO queue helpers, WQ allocation helpers, and hardware force-drop/control functions.

## Integration Points
Netdev `ndo_start_xmit` routes to `hinic3_xmit_frame`. NAPI or interrupt completion calls `hinic3_tx_poll`. Queue open/close code allocates/configures/free TX resources and calls `hinic3_flush_txqs` before teardown. Hardware SQ context and CI-table setup from `hinic3_nic_io.c` are prerequisites.

## Risks
Descriptor construction is tightly coupled to hardware bitfields and owner toggling. Unsupported encapsulated checksum packets fall back to `skb_checksum_help`, which can fail but the helper's return is not checked in `hinic3_tx_csum`. Error paths drop packets without updating many stats fields despite stat counters existing. Flow-control thresholds are dynamically adjusted and can be too low for unusual SG counts. Completion logic assumes every posted WQE has valid `tx_info` at its first PI.

## Test/Build Signals
Build signals include netdev queue API compatibility and descriptor structure visibility. Runtime signals include successful TCP/UDP checksum offload, TSO, VLAN insert, VXLAN handling, TX queue wake/stop behavior, no DMA mapping leaks on failures, and clean queue drain during close.
