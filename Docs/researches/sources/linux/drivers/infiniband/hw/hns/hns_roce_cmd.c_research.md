# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_cmd.c

## Purpose
This file implements the HNS RoCE mailbox command layer. It posts commands through hardware callbacks, supports polling and event-driven completion modes, manages command tokens, and allocates DMA-backed mailbox buffers.

## Important APIs/Data Structures
- `hns_roce_cmd_mbox()` is the main command submission API.
- `hns_roce_cmd_event()` completes event-mode commands from async event handling using a token, status, and output parameter.
- `hns_roce_cmd_init()`/`hns_roce_cmd_cleanup()` create and destroy the command DMA pool.
- `hns_roce_cmd_use_events()` allocates command contexts and enables event mode; `hns_roce_cmd_use_polling()` disables it.
- `hns_roce_alloc_cmd_mailbox()` and `hns_roce_free_cmd_mailbox()` manage 4 KiB DMA mailbox buffers.
- `hns_roce_create_hw_ctx()` and `hns_roce_destroy_hw_ctx()` wrap create/destroy context mailbox commands.

## Control Flow
`hns_roce_cmd_mbox()` optionally checks mailbox availability, fills an `hns_roce_mbox_msg`, and dispatches to event or polling mode. Polling mode serializes on `poll_sem`, posts through `hr_dev->hw->post_mbox()`, then waits through `poll_mbox_done()`. Event mode serializes available contexts with `event_sem`, takes a free context under `context_lock`, assigns a token, posts the command, and waits up to `HNS_ROCE_CMD_TIMEOUT_MSECS` for `hns_roce_cmd_event()` to complete it.

## Dependencies
The file depends on `hns_roce_common.h`, `hns_roce_device.h`, and `hns_roce_cmd.h`. It relies on hardware callbacks `post_mbox`, `poll_mbox_done`, and optional `chk_mbox_avail`, plus kernel semaphores, completions, spinlocks, DMA pools, and DFX counters.

## Integration Points
CQ, QP, MR, SRQ, EQ, and HEM code use this command layer to create, destroy, modify, query, and program hardware contexts. Async event queue handling must call `hns_roce_cmd_event()` for mailbox completion events when event mode is enabled.

## Risks
Event-mode context allocation uses token modulo indexing and assumes tokens in events match current context tokens; stale or corrupt tokens are rejected but leave the original command to timeout. `context->busy` is cleared without retaking `context_lock`, so correctness depends on the semaphore limiting concurrent reuse and context selection. Hardware callback failures directly propagate to resource creation paths.

## Test/Build Signals
Build signals include DMA pool API compatibility and command enum consistency. Runtime tests should exercise polling mode during early init, event mode after EQ setup, timeout handling, invalid token events, mailbox allocation failure, and context create/destroy command wrappers.
