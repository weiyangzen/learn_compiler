# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_cmdq.c

## Purpose
This file implements ERDMA's synchronous command queue. It allocates command SQ/CQ/EQ resources, writes their DMA addresses and doorbell records to device registers, posts command WQEs, waits for completions by interrupt or polling, extracts response data, and manages command queue health state.

## Important APIs/Data Structures
- `erdma_cmdq_init()`, `erdma_finish_cmdq_init()`, and `erdma_cmdq_destroy()` manage command queue lifecycle.
- `erdma_cmdq_build_reqhdr()` prepares command headers with submodule and opcode.
- `erdma_post_cmd_wait()` is the primary command submission API used by other ERDMA files.
- `struct erdma_comp_wait` instances are allocated from `wait_pool` and tracked by `comp_wait_bitmap`.
- Command queue state bits record OK, timeout, and context allocation errors.

## Control Flow
Initialization sets the maximum outstanding command count, initializes the credit semaphore and wait pool, allocates coherent SQ and CQ buffers, allocates doorbell records from the DB pool, initializes a command EQ, writes all queue addresses/depths/doorbell record addresses to BAR registers, and marks the command queue OK. `erdma_finish_cmdq_init()` arms the command CQ after hardware init.

Posting a command consumes a credit, allocates a completion wait context, copies the request into the SQ at the current producer index, injects WQEBB count, context cookie, and next index into the header, rings the SQ doorbell, then either sleeps for completion or polls depending on `sleepable`. Completion handling consumes command EQEs, polls valid CQEs, maps each CQE back to the SQE context cookie, copies 16 bytes of response data, marks the wait context finished, completes the waiter, rearms the CQ, and notifies the EQ.

## Dependencies
- Depends on `erdma.h` for command queue structures, register accessors, `get_queue_entry()`, and EQ helpers.
- Depends on `erdma_hw.h` masks, register offsets, descriptor shifts, and command queue sizes.
- Uses coherent DMA allocation, DMA pools, spinlocks, semaphores, completions, jiffies timeouts, and memory barriers.

## Integration Points
- `erdma_main.c` initializes command queue before querying attributes and creating CEQs.
- `erdma_eq.c` uses command queue commands to create/destroy CEQs.
- `erdma_qp.c`, `erdma_cm.c`, and other verbs paths issue firmware commands through `erdma_post_cmd_wait()`.
- The common IRQ handler in `erdma_main.c` calls `erdma_cmdq_completion_handler()`.

## Risks
- Timeouts clear the OK state bit and set timeout state, effectively disabling future commands.
- `get_comp_wait()` failure also clears OK state because the driver cannot correlate completions safely.
- Non-sleepable calls busy-wait on credits and poll completions, so callers must use this mode only where sleeping is unsafe and latency is bounded.
- Completion correlation depends on context cookies embedded in SQE headers and valid hardware `sqe_idx` values.

## Test/Build Signals
- Runtime probe depends heavily on this file: device query, firmware info, device config, EQ create, and later QP/CQ/MR commands require command queue success.
- Failure signals include `-ENODEV` when command queue state is not OK, `-ETIME` on timeout, and `-EIO` on nonzero command completion syndrome.
