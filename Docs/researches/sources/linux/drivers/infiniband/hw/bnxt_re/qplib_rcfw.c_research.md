# Research: sources/linux/drivers/infiniband/hw/bnxt_re/qplib_rcfw.c

## Purpose

`qplib_rcfw.c` implements the RDMA Controller Firmware communication channel. It allocates and enables the command queue and completion/event queue, posts firmware commands, waits or polls for responses, handles command completions, dispatches async function/QP events, initializes and deinitializes firmware, and manages the CREQ interrupt path.

This file is the slow-path transport used by qplib fast-path/resource/SP code to send firmware commands safely while handling detach, recovery, and firmware-stall semantics.

## Important APIs/Data Structures

Public APIs implemented here include `bnxt_qplib_alloc_rcfw_channel()`, `bnxt_qplib_free_rcfw_channel()`, `bnxt_qplib_enable_rcfw_channel()`, `bnxt_qplib_disable_rcfw_channel()`, `bnxt_qplib_rcfw_start_irq()`, `bnxt_qplib_rcfw_stop_irq()`, `bnxt_qplib_rcfw_send_message()`, `bnxt_qplib_init_rcfw()`, and `bnxt_qplib_deinit_rcfw()`.

Core structures come from `qplib_rcfw.h`:

- `bnxt_qplib_rcfw`: channel object containing PCI device, resource pointer, command queue context, CREQ context, CRSQE shadow table, QP lookup table, table lock, command depth, interrupt-enabled counter, inflight semaphore, timeout counter, max timeout, and RoCE mirror flag.
- `bnxt_qplib_cmdq_ctx`: command hardware queue, mailbox mapping, waitqueue, firmware state flags, last response timestamp, and command sequence number.
- `bnxt_qplib_creq_ctx`: CREQ hardware queue, doorbell mapping, stats, tasklet, async event handler, ring ID, MSI-X vector, IRQ name, and requested flag.
- `bnxt_qplib_crsqe`: per-cookie shadow response entry tracking response pointer, request size, free slots, opcode, waiter state, internal command state, and in-use state.
- `bnxt_qplib_cmdqmsg`: generic command wrapper containing request, response, side buffer, sizes, and blocking flag.

## Control Flow

Channel allocation creates a CREQ hardware queue, creates the CMDQ hardware queue sized by command depth, allocates the CRSQE shadow table, initializes the QP table lock, and caches the firmware timeout from chip context.

Channel enable resets command sequence state, sets `FIRMWARE_FIRST_FLAG`, initializes the command waitqueue, stores the async event handler, maps the command mailbox BAR, maps the CREQ doorbell BAR, starts the CREQ IRQ/tasklet, initializes the nonblocking inflight semaphore, and writes the CMDQ/CREQ initialization mailbox to firmware.

Command send begins in `bnxt_qplib_rcfw_send_message()`. Nonblocking messages acquire `rcfw_inflight`; blocking messages bypass the shadow-depth semaphore. `__bnxt_qplib_rcfw_send_message()` extracts the opcode, runs sanity checks for detached/stalled/uninitialized firmware, posts the command through `__send_message()`, then waits with one of three modes: busy blocking for `msg->block`, interrupt-backed sleep wait when CREQ IRQs are enabled, or self-polling when interrupts are disabled.

`__send_message()` holds the CMDQ hardware lock, checks free slots, assigns a cookie, initializes the matching CRSQE, optionally programs side-buffer response DMA fields, copies the request across one or more 16-byte command queue entries, increments the sequence number, writes the producer mailbox, and triggers the command doorbell.

CREQ IRQ handling schedules `bnxt_qplib_service_creq()`. The tasklet consumes valid CREQ entries under the CREQ hardware lock, updates `cmdq.last_seen`, dispatches QP events and function events, advances the CREQ consumer, rings the CREQ doorbell, and wakes command waiters that received completions.

Command completions are handled in `bnxt_qplib_process_qp_event()` for non-error QP events. It decodes the cookie, finds the CRSQE, copies the response into the waiter buffer when alive, clears in-use state, advances CMDQ consumer by request size, and handles the special timed-out create-AH cleanup case by posting a no-waiter destroy-AH command.

Firmware initialization builds `INITIALIZE_FW`, optionally supplies context table page directories and levels for non-VF non-P5/P7 devices, sets capability flags for hardware retransmission, optimized modify-QP, L2 VF resource management, and RoCE mirror, passes the stats context ID, and marks firmware initialized on success. Deinitialization sends `DEINITIALIZE_FW` and clears the initialized flag.

## Dependencies

This file depends on Linux interrupt, spinlock, PCI, prefetch, and delay facilities. Internal dependencies include `roce_hsi.h` for command/CREQ formats, `qplib_res.h` for hardware queue and doorbell helpers, `qplib_rcfw.h` for channel types, `qplib_sp.h` for feature helpers, `qplib_fp.h` for `bnxt_qplib_mark_qp_error()`, and `qplib_tlv.h` for TLV command handling.

The code depends on resource-layer helpers such as `bnxt_qplib_alloc_init_hwq()`, `bnxt_qplib_free_hwq()`, `bnxt_qplib_get_qe()`, `bnxt_qplib_hwq_incr_cons()`, `bnxt_qplib_ring_nq_db()`, `bnxt_qplib_base_pg_size()`, and `bnxt_qplib_get_base_addr()`-style page table data.

## Integration Points

`main.c` allocates/enables the RCFW channel before initializing firmware and uses RCFW lifecycle APIs during recovery/removal. It supplies the AEQ handler that converts function/QP/CQ async events into RDMA events.

`qplib_fp.c`, `qplib_res.c`, and qplib slow-path modules send create, modify, query, destroy, context, GID, CC, and resource commands through `bnxt_qplib_rcfw_send_message()`. QP async error events use the QP table populated by QP creation in `qplib_fp.c`.

The bnxt_en/L2 side allocates the CREQ ring ID through HWRM; this file only maps the BAR doorbells, requests the CREQ IRQ, and tells firmware where the command queue and CREQ ring live.

## Risks

Command completion correctness depends on cookie reuse, CRSQE lifetime, request-size accounting, and CMDQ producer/consumer synchronization. A stale or reused cookie before `is_in_used` clears can copy a response into the wrong waiter or advance the command queue incorrectly.

Firmware detach and stall semantics are intentionally different. Detached devices map destroy-like commands to success through `bnxt_qplib_map_rc()`, while suspected firmware stall sets `FIRMWARE_STALL_DETECTED` and returns timeouts. Mixing these states can either leak resources or falsely claim successful teardown.

CREQ and CMDQ locks nest in completion processing. Changes to locking or tasklet invocation from wait paths can deadlock if the nesting assumptions are broken.

Timeout handling for create-AH is special: if the waiter is gone but firmware later reports a successful AH create, the driver posts a no-waiter destroy-AH command. Failure of that cleanup is explicitly tolerated but can leak AH firmware resources.

Side-buffer DMA response programming requires response size and DMA address to be set before the command is copied to the CMDQ. Incorrect sizing can produce firmware memory overwrites or truncated query results.

## Test/Build Signals

Build signals include matching command and CREQ structure fields from `roce_hsi.h`, correct tasklet API usage, and prototype compatibility with `qplib_rcfw.h`.

Runtime signals include successful CREQ/CMDQ allocation, BAR mapping, IRQ request, initial command doorbell, `QUERY_VERSION`, `INITIALIZE_FW`, normal command completions, async QP error delivery, function event dispatch, and clean `DEINITIALIZE_FW`.

Stress tests should include many concurrent nonblocking commands to exercise `RCFW_CMD_NON_BLOCKING_SHADOW_QD`, blocking commands from non-sleepable-sensitive paths, command queue full handling, interrupt-disabled polling, firmware fatal detach wakeups, CREQ IRQ restart after recovery, and forced command timeout/stall behavior.
