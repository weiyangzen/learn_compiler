# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/wq.c

## Purpose
`wq.c` allocates and initializes the common mlx5 work queue layouts used by send, receive, completion, and linked-list queues. It centralizes DMA buffer allocation, doorbell-record setup, queue sizing, reset, debug dump, and destruction.

## Important APIs And Data Structures
- Creation APIs: `mlx5_wq_cyc_create()`, `mlx5_wq_qp_create()`, `mlx5_cqwq_create()`, and `mlx5_wq_ll_create()`.
- Reset/destruction APIs: `mlx5_wq_cyc_reset()`, `mlx5_wq_ll_reset()`, and `mlx5_wq_destroy()`.
- `struct mlx5_wq_param` supplies buffer parameters, DB-npage pointer, and linear/fragments settings.
- `struct mlx5_wq_ctrl` stores the allocated mlx5 buffer, DMA address, doorbell record, and memory key.
- Queue objects from `wq.h` include cyclic WQs, QP-style paired queues, completion queues, and linked-list WQs.

## Control Flow
Each create function computes queue size and stride from firmware context fields, allocates a mlx5 buffer through core allocator helpers, initializes doorbell records, and fills the runtime queue object with masks, counters, buffer pointers, and log sizes. Cyclic and CQ queues use power-of-two masks to translate producer/consumer counters into array indexes.

QP creation splits the allocation into send and receive queue regions and initializes both halves. Linked-list creation initializes the next-pointer chain in every WQE so hardware/software can walk free entries, then resets head/tail/counter state. Destroy frees the underlying buffer and associated control resources.

## Dependencies
- mlx5 core allocator and doorbell-record helpers from `mlx5_core.h` and `linux/mlx5/driver.h`.
- Firmware context layout macros for WQ and CQ fields.
- Debug output uses `mlx5_core_dbg()` and memory dump helpers.

## Integration Points
- mlx5 Ethernet queues, RDMA queues, command queues, test queues, and CQ handling share these constructors.
- `wc.c` uses `mlx5_cqwq_create()` and `mlx5_wq_cyc_create()` for its temporary WC probe objects.
- Inline helpers in `wq.h` assume fields initialized here, especially masks, sizes, doorbell pointers, and counters.

## Risks
- Queue sizes, strides, and masks must match both firmware context and allocated buffer dimensions; off-by-one errors can corrupt DMA memory.
- Doorbell records are shared with hardware, so initialization and reset ordering must be visible before objects are armed.
- Linked-list queue initialization writes next indexes into WQEs and is sensitive to WQE stride and endian format.
- Destroy only handles backing allocation; callers must ensure firmware objects are already quiesced.

## Test/Build Signals
- Build coverage is provided by any mlx5 configuration that creates CQs, SQ/RQ WQs, or linked-list queues.
- Runtime signals include allocation failures, firmware object creation failures in callers, queue wrap behavior, and debug WQE dumps.
- Stress tests should cover minimum and maximum queue sizes, wraparound counters, QP split offsets, and linked-list reset/reuse.
