# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_tx.h

## Purpose
This header defines the HINIC3 TX hardware descriptor formats, SQ control bitfields, offload constants, TX queue state, dynamic TX resource structure, and TX public APIs.

## Important APIs and Data Structures
It declares `hinic3_alloc_txqs`, `hinic3_free_txqs`, `hinic3_alloc_txqs_res`, `hinic3_free_txqs_res`, `hinic3_configure_txqs`, `hinic3_xmit_frame`, `hinic3_tx_poll`, and `hinic3_flush_txqs`. Data structures include `hinic3_sq_wqe_desc`, `hinic3_sq_task`, `hinic3_sq_wqe_combo`, `hinic3_txq_stats`, `hinic3_dma_info`, `hinic3_tx_info`, `hinic3_txq`, and `hinic3_dyna_txq_res`. Enums describe WQE format, extended/compact encoding, task-section length, and software offload flags.

## Control Flow
The header's macros are used by TX implementation to encode descriptor control length, queue info, payload offset, MSS, task flags, and VLAN insertion. Queue structures bind software state to the hardware SQ from NIC IO and hold per-packet DMA info for completion cleanup.

## Dependencies
The header includes Linux bitops, IP, IPv6, netdevice, and checksum headers. It references `struct hinic3_io_queue` and `struct hinic3_sq_bufdesc` through included NIC IO/WQ context in consuming files.

## Integration Points
`hinic3_tx.c` is the primary implementation consumer. Netdev setup uses the API declarations for queue lifecycle and transmit callback wiring. Hardware queue context setup must use compatible SQ WQEBB sizing from `hinic3_nic_io.h`.

## Risks
Hardware descriptor layout and bit masks are ABI-sensitive. `SQ_CTRL_QUEUE_INFO_GET` expects a little-endian field and converts before extracting; misuse with CPU-endian values would decode incorrectly. `HINIC3_MAX_SQ_SGE`, payload offset limit, and compact WQE length limit must match hardware capability.

## Test/Build Signals
Compile-time signals include successful bitfield macro use and no structure packing regressions. Runtime signals include valid TX descriptors for compact, multi-fragment, offloaded, and VLAN packets and correct completion reclamation.
