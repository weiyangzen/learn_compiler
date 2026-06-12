# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.c

## Purpose
`hinic_hw_wq.c` implements the generic work queue allocator and WQE ring operations used by HiNIC command queues and packet queues. It owns DMA page allocation, WQ block leasing from a WQ set, shadow buffering for WQEs that cross page boundaries, producer/consumer index accounting, and command-queue-specific WQ allocation.

## Important APIs/Data Structures
Public entry points include `hinic_wqs_alloc`, `hinic_wqs_free`, `hinic_wq_allocate`, `hinic_wq_free`, `hinic_wqs_cmdq_alloc`, `hinic_wqs_cmdq_free`, `hinic_get_wqe`, `hinic_return_wqe`, `hinic_put_wqe`, `hinic_read_wqe`, `hinic_read_wqe_direct`, and `hinic_write_wqe`. The file operates on `struct hinic_wqs`, `struct hinic_wq`, and `struct hinic_cmdq_pages` declared in `hinic_hw_wq.h`.

## Control Flow
WQ set setup allocates page address arrays, allocates coherent DMA pages, builds a circular free-block list, and initializes a semaphore. Per-WQ allocation leases one block, validates power-of-two sizes/depths, assigns block addresses, allocates the WQ pages described by that block, and initializes atomic ring state. WQE posting first reserves space by subtracting from `delta`, advances `prod_idx`, and returns either a direct ring address or a shadow WQE buffer when the WQE wraps across WQ pages. Reads use `cons_idx` and similar wrap detection. Completion/free paths advance `cons_idx` and restore `delta`.

## Dependencies
The file depends on Linux PCI/DMA APIs, devm memory helpers, atomics, semaphores, `vzalloc`, endian helpers, `hinic_hw_if.h`, `hinic_hw_wqe.h`, `hinic_hw_wq.h`, and `hinic_hw_cmdq.h`.

## Integration Points
Packet SQ/RQ code uses this layer indirectly through QP helpers. Command queue initialization uses `hinic_wqs_cmdq_alloc` for smaller command blocks. Context programming uses `block_paddr`, `block_vaddr`, and the page-address table produced here.

## Risks
Ring accounting is sensitive: incorrect WQE size, non-power-of-two depth, or bad `delta` handling can corrupt queue state. Shadow WQE copy-back is required only for wrapped WQEs, so callers must invoke the write path after filling a returned shadow pointer. DMA allocation failures must unwind both coherent pages and devm arrays. The semaphore protects free-block bookkeeping but not higher-level queue posting concurrency.

## Test/Build Signals
Compile signals include successful hinic build and no type mismatches against `hinic_hw_wq.h`. Runtime signals include successful command queue creation, hardware interface up/down cycles, high-volume Tx/Rx traffic across ring wrap boundaries, and absence of DMA mapping or queue allocation errors.
