# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/srq.c

## Purpose

This file implements mlx4 shared receive queue lifecycle support. It allocates SRQ firmware context memory, creates and destroys SRQs in hardware, dispatches SRQ async events to registered callbacks, arms SRQs, queries SRQ state, and maintains the SRQ lookup table.

It supports both native/PF resource allocation and multifunction mode, where SRQ resource reservation is mediated through `MLX4_CMD_ALLOC_RES` and `MLX4_CMD_FREE_RES`.

## Important APIs and Data Structures

- Public APIs exported with `EXPORT_SYMBOL_GPL`: `mlx4_srq_alloc()`, `mlx4_srq_free()`, `mlx4_srq_arm()`, `mlx4_srq_query()`, and `mlx4_srq_lookup()`.
- Table lifecycle: `mlx4_init_srq_table()` and `mlx4_cleanup_srq_table()`.
- Event path: `mlx4_srq_event()` looks up an SRQ by number, takes a nonzero refcount, calls `srq->event()`, and completes pending free when the refcount reaches zero.
- ICM helpers: `__mlx4_srq_alloc_icm()`, `__mlx4_srq_free_icm()`, plus multifunction wrappers `mlx4_srq_alloc_icm()` and `mlx4_srq_free_icm()`.
- Firmware command helpers: `mlx4_SW2HW_SRQ()`, `mlx4_HW2SW_SRQ()`, `mlx4_ARM_SRQ()`, and `mlx4_QUERY_SRQ()`.
- `struct mlx4_srq_table`: accessed through `mlx4_priv(dev)->srq_table`; contains a spinlock, radix tree, and bitmap.
- `struct mlx4_srq`: carries `srqn`, queue sizing fields, callback, refcount, and completion used by this file.

## Control Flow

`mlx4_init_srq_table()` initializes the spinlock and radix tree. On non-slave devices, it also initializes a bitmap sized by `dev->caps.num_srqs` with the reserved SRQ range excluded.

`mlx4_srq_alloc()` reserves an SRQ number and ICM tables, inserts the SRQ in the radix tree, allocates a command mailbox, fills `struct mlx4_srq_context` with log size, stride, XRCD, CQ number, page size, MTT base address, PD, and doorbell record address, then sends `SW2HW_SRQ`. On success it initializes the completion and sets the refcount to one. On failure it removes the radix-tree entry and frees ICM resources.

`mlx4_srq_free()` sends `HW2SW_SRQ`, removes the radix-tree entry, drops the caller's refcount, waits for any event callback reference to finish, and frees the SRQ ICM resources. `mlx4_srq_event()` uses the same refcount/completion protocol to avoid freeing an SRQ while its async callback is running.

`mlx4_srq_arm()` sends the ARM command with a limit watermark. `mlx4_srq_query()` allocates a mailbox, sends QUERY_SRQ, reads `limit_watermark`, and frees the mailbox.

In multifunction mode, `mlx4_srq_alloc_icm()` and `mlx4_srq_free_icm()` delegate resource reservation/freeing to the master through wrapped resource commands instead of directly manipulating PF-owned bitmap/table state.

## Dependencies

The file depends on the mlx4 command interface, command mailboxes, ICM table helpers, bitmap allocation, radix tree APIs, refcount/completion primitives, and fields in `dev->caps`. It includes public mlx4 SRQ and command headers and internal `mlx4.h`/`icm.h`.

## Integration Points

Consumers create SRQs through `mlx4_srq_alloc()` and pass in a PD number, CQ number, XRCD, MTT, doorbell record address, and initialized `struct mlx4_srq`. Event EQ handling calls `mlx4_srq_event()` when firmware reports an SRQ event. The resource tracker in `resource_tracker.c` calls `__mlx4_srq_alloc_icm()` and `__mlx4_srq_free_icm()` for master-side SRQ resource management.

SRQs are discoverable through `mlx4_srq_lookup()`, which uses RCU read-side protection around the radix tree lookup.

## Risks

The radix-tree entry must not outlive hardware ownership or be removed while an event callback is active. The refcount/completion protocol is therefore central. Any missed `refcount_dec_and_test()` or completion could hang free or permit use-after-free.

The SRQ number is masked by `dev->caps.num_srqs - 1` on lookup/event paths, so the capability value must be a suitable range for this masking scheme. The error message in `mlx4_srq_free_icm()` says "cq" when freeing an SRQ, which is only diagnostic but can confuse failure triage.

## Test and Build Signals

Build coverage comes from compiling mlx4 SRQ support. Runtime signals include successful SRQ create/query/arm/free cycles, async SRQ event callback delivery, freeing while an event is in flight, native PF allocation, and multifunction wrapped allocation. Fault-injection around mailbox allocation, radix insertion, SW2HW failure, and HW2SW failure would exercise the key unwind paths.
