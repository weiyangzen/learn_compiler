# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/eq.h

## Purpose
Declares mlx5 event queue data structures and internal EQ management APIs, including helpers to read EQ entries and update consumer indexes.

## Important APIs/Data Structures
`struct mlx5_eq` stores fragment buffer control, device pointer, CQ table, doorbell, consumer index, vector/IRQ numbers, EQ number, debug resource, and IRQ handle. `struct mlx5_eq_async` adds an IRQ notifier and lock for async EQ handling. `struct mlx5_eq_comp` adds completion IRQ notifier, tasklet context, and list linkage. Inline helpers are `eq_get_size()`, `get_eqe()`, `next_eqe_sw()`, and `eq_update_ci()`.

## Control Flow
`next_eqe_sw()` checks ownership against the consumer index and returns the next software-owned EQE or NULL. `eq_update_ci()` writes the consumer index and EQ number to the doorbell, choosing arm or no-arm offset, then issues a write memory barrier.

## Dependencies
Depends on mlx5 driver, EQ, and CQ kernel headers, fragment buffer helpers, tasklets, radix trees, spinlocks, notifier blocks, and MMIO doorbell semantics.

## Integration Points
Used by mlx5 EQ implementation files and consumers such as `clock.c` through notifier registration. CQ management APIs connect completion queues to EQs, and synchronization helpers support teardown/recovery paths.

## Risks
Doorbell writes require endian handling and ordering; `eq_update_ci()` deliberately uses raw write plus barrier. `next_eqe_sw()` depends on correct owner-bit toggling across ring wrap. EQ teardown must coordinate IRQ synchronization with CQ/tasklet processing to avoid stale events.

## Test/Build Signals
Build EQ table, CQ, debugfs, RFS, and IRQ paths with relevant configs. Runtime signals include correct EQ polling, no missed/duplicated EQEs across wrap, successful CQ add/delete, and clean IRQ synchronization during unload or command EQ recovery.
