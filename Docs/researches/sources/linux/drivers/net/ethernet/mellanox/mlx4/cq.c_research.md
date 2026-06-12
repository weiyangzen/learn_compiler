# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/cq.c

## Purpose
This file implements mlx4 core completion queue management: CQ event dispatch, tasklet deferral, firmware CQ state transitions, CQ number/ICM allocation, CQ context programming, resize/modify operations, and CQ table lifetime.

## Important APIs/Data Structures
Important APIs are `mlx4_cq_tasklet_cb()`, `mlx4_cq_completion()`, `mlx4_cq_event()`, `mlx4_cq_modify()`, `mlx4_cq_resize()`, `mlx4_cq_alloc()`, `mlx4_cq_free()`, `mlx4_init_cq_table()`, and `mlx4_cleanup_cq_table()`. Key structures are `struct mlx4_cq`, `struct mlx4_cq_table`, `struct mlx4_eq_tasklet`, `struct mlx4_cq_context`, command mailboxes, MTTs, UARs, and the CQ radix tree.

## Control Flow
Completion events look up CQs by masked CQN in the radix tree and invoke completion callbacks. The default CQ callback queues work onto an EQ tasklet, which processes CQs for a bounded time and reschedules if needed. Allocation reserves/maps ICM, inserts the CQ into the radix tree, fills a firmware context with EQ, UAR, MTT, size, timestamp, and doorbell data, optionally initializes CQEs to `0xcc`, and sends `SW2HW_CQ`. Freeing sends `HW2SW_CQ`, removes radix-tree visibility, synchronizes IRQs, waits for references, and releases ICM.

## Dependencies
The file depends on mlx4 command helpers, ICM/table helpers, bitmaps from `alloc.c`, radix trees, tasklets, IRQ synchronization, user copy for user CQs, and exported mlx4 CQ/device headers.

## Integration Points
`en_cq.c` uses `mlx4_cq_alloc()`, `mlx4_cq_free()`, `mlx4_cq_modify()`, and CQ arming through the mlx4 CQ abstraction. `cmd.c` supplies the command mailbox and firmware command execution path.

## Risks
CQ lifetime relies on RCU lookup assumptions, IRQ synchronization, refcounts, and tasklet list discipline. User CQ initialization can fail and fall back by disabling SW CQ init. Multifunction devices allocate/free CQ resources through firmware commands rather than local bitmaps, so error handling differs by mode.

## Test/Build Signals
Build should validate command opcodes, CQ context fields, and exported symbols. Runtime signals include successful CQ allocation/free, resize/modify firmware commands, completion callback delivery, bogus CQN debug handling, tasklet rescheduling under load, and clean radix-tree/bitmap cleanup.
