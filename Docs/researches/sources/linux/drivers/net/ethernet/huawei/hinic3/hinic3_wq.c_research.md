# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_wq.c

## Purpose
This file implements HINIC3 work queue creation, destruction, reset, multi-element allocation, and chip logical address setup. It is the low-level queue allocator used by NIC SQ/RQ code and potentially other HINIC3 hardware queues.

## Important APIs and Data Structures
Public APIs are `hinic3_wq_create`, `hinic3_wq_destroy`, `hinic3_wq_reset`, `hinic3_wq_get_multi_wqebbs`, and `hinic3_wq_is_0_level_cla`. Internal helpers allocate queue pages and initialize the WQ block. `struct hinic3_wq` holds queue pages, producer/consumer indices, depth, mask, and either direct or indirect CLA mapping.

## Control Flow
`hinic3_wq_create` validates depth and WQEBB size, aligns hardware page size to `HINIC3_MIN_PAGE_SIZE`, clears the WQ, initializes queue pages, and allocates pages. `wq_init_wq_block` uses level-0 CLA when there is one page by pointing the block at the page itself; otherwise it allocates a minimum-size coherent page table and writes big-endian page physical addresses. Destroy frees the indirection table when present and releases queue pages. Reset zeroes indices and all queue pages. `hinic3_wq_get_multi_wqebbs` reserves a run of WQEBBs and splits it into first and second parts if the run crosses a queue page boundary.

## Dependencies
The file depends on Linux DMA mapping and HINIC3 aligned queue page allocation. It uses `is_power_of_2`, `ALIGN`, `cpu_to_be64`, and device logging through `hinic3_hwdev`.

## Integration Points
`hinic3_nic_io.c` creates SQ and RQ WQs. `hinic3_tx.c` uses single and multi-WQEBB allocation for packet descriptors. `hinic3_rx.c` accesses WQ pages to configure RQ WQEs. Queue context programming uses the WQ page and block physical addresses prepared here.

## Risks
Multi-page WQs are limited by `WQ_MAX_NUM_PAGES`, which is derived from the minimum page size divided by 64-bit addresses. The WQ page table is big-endian, while many NIC descriptors are little-endian, so endian conversion mistakes are easy. Producer index advances happen before descriptor population, requiring callers to roll back on mapping failures.

## Test/Build Signals
Build signals include successful HINIC3 queue code compilation. Runtime signals include correct WQ allocation at minimum/maximum supported depths, descriptor addressing across page boundaries, valid firmware queue contexts, and no DMA leaks on create failures.
