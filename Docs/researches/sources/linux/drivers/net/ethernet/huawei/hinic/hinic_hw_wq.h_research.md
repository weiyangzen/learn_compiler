# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.h

## Purpose
`hinic_hw_wq.h` declares the host-side work queue structures and APIs used by the HiNIC hardware queue layer. It exposes a common abstraction for command queues, send queues, and receive queues while hiding the implementation details of coherent page allocation and wrap handling in `hinic_hw_wq.c`.

## Important APIs/Data Structures
`struct hinic_wq` is the central ring descriptor: it stores page/block indexes, WQEBB size, page size, queue depth, maximum WQE size, page count, shadow WQE buffers, shadow indexes, atomic producer/consumer indexes, free-space `delta`, and a ring mask. `struct hinic_wqs` manages a pool of WQ blocks and uses `struct hinic_free_block` plus a semaphore to allocate blocks. `struct hinic_cmdq_pages` is the command queue variant. The public API covers WQ set allocation/free, per-WQ allocation/free, WQE get/read/put/return/write, and command queue allocation/free.

## Control Flow
This header does not implement control flow, but it defines the lifecycle expected by callers: allocate a WQ set, allocate one or more WQs, post WQEs by `hinic_get_wqe` plus queue-specific preparation, copy back wrapped WQEs via `hinic_write_wqe`, consume WQEs via read helpers, and finally free WQs then the set.

## Dependencies
It includes Linux type, semaphore, and atomic headers, plus `hinic_hw_if.h` and `hinic_hw_wqe.h`. It is tightly coupled to `struct hinic_hw_wqe` and the hardware interface that supplies the PCI device for DMA operations.

## Integration Points
Higher-level QP code wraps these APIs into SQ/RQ-specific helpers. Tx and Rx paths depend on queue indices, available WQEBBs, and WQE address translation supplied by this abstraction. Command queue setup uses the command-specific allocation entry points.

## Risks
The exposed fields make this a low-level contract rather than an opaque object. Callers can accidentally read or modify atomics, masks, or shadow pointers outside the intended helpers. Queue depths, WQEBB sizes, and max WQE sizes must match the hardware WQE layouts in `hinic_hw_wqe.h`.

## Test/Build Signals
Build signals are header/API compatibility across QP, command queue, Tx, and Rx users. Runtime signals include successful allocation with valid queue depths, correct ring wrap operation, no WQE leaks during close, and stable packet I/O under queue exhaustion and recovery.
