# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_rx.h

## Purpose
`hinic_rx.h` declares the logical Rx queue interface used by `hinic_main.c` and implemented by `hinic_rx.c`. It also defines the queue statistics structure and checksum error constants used to interpret Rx CQE status.

## Important APIs/Data Structures
`struct hinic_rxq_stats` stores packets, bytes, total errors, checksum errors, other errors, allocation errors, and a `u64_stats_sync` sequence counter. `struct hinic_rxq` binds a Linux `net_device`, hardware `struct hinic_rq`, statistics, IRQ name, buffer length/shift, and NAPI object. Public functions are `hinic_rxq_get_stats`, `hinic_init_rxq`, and `hinic_clean_rxq`. Constants include `HINIC_RX_CSUM_OFFLOAD_EN`, `HINIC_RX_CSUM_HW_CHECK_NONE`, and `HINIC_RX_CSUM_IPSU_OTHER_ERR`.

## Control Flow
The header defines the lifecycle contract: initialize one logical Rx queue for a hardware RQ and netdev, fetch queue stats while the interface is active, and clean the queue during teardown. NAPI and IRQ handling are internal to the implementation but represented in the object layout.

## Dependencies
It includes Linux type, netdevice, u64 stats, and interrupt headers, plus `hinic_hw_qp.h` for the hardware queue type.

## Integration Points
`hinic_main.c` allocates an array of `struct hinic_rxq`, calls initialization for each hardware RQ, aggregates stats through `hinic_rxq_get_stats`, and calls cleanup on close/remove paths. The Rx implementation uses the checksum constants with CQE status bit extraction macros from `hinic_hw_wqe.h`.

## Risks
The stats structure includes `alloc_skb_err`, but the implementation in the listed file does not update or report it, which may limit diagnostics for receive allocation failures. Callers must not assume `errors` is independently maintained; `hinic_rxq_get_stats` derives it from checksum plus other errors.

## Test/Build Signals
Build signals include successful inclusion by main and Rx source. Runtime signals include correct per-queue NAPI allocation, stable stat reads on 32-bit and 64-bit platforms, valid checksum error accounting, and clean queue teardown without IRQ/NAPI leaks.
