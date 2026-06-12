# Research: sources/linux/drivers/misc/mei/interrupt.c

## Purpose
`interrupt.c` contains the shared MEI interrupt-thread read/write engine. It validates incoming MEI headers, parses extended and DMA-ring metadata, dispatches HBM packets, routes client payloads, drains write/control queues, completes callbacks, and runs the stall/connect timeout timer.

## Important APIs/Data Structures
Exported APIs are `mei_irq_compl_handler()`, `mei_irq_read_handler()`, `mei_irq_write_handler()`, `mei_schedule_stall_timer()`, and `mei_timer()`. Important data structures include `struct mei_msg_hdr`, `struct mei_ext_meta_hdr`, `struct mei_ext_hdr_vtag`, `struct mei_ext_hdr_gsc_f2h`, `struct mei_cl`, `struct mei_cl_cb`, the device queues `write_waiting_list`, `ctrl_wr_list`, `write_list`, and client read queues `rd_pending`/completed callbacks.

## Control Flow
The hardware IRQ thread calls `mei_irq_read_handler()` when read slots are available. It reads and validates the primary header, reads extended metadata and DMA extension words if present, dispatches HBM packets to `mei_hbm_dispatch()`, or finds a connected client by host/ME address and passes the payload to `mei_cl_irq_read_msg()`. Reads may allocate fixed-address callbacks, validate vtag/GSC metadata, read from the DMA ring or slots, and move complete callbacks to the completion list. `mei_irq_write_handler()` acquires the host buffer, completes prior waiting writes, sends queued control operations, then sends data writes. `mei_timer()` detects HBM init stalls and client connect/disconnect timeouts.

## Dependencies
This file depends on `mei_dev.h`, `hbm.h`, and `client.h`, plus shared hardware helpers such as `mei_read_hdr()`, `mei_read_slots()`, `mei_count_full_read_slots()`, `mei_hbuf_empty_slots()`, and `mei_hbuf_acquire()`. It uses runtime PM autosuspend requests and Linux wait/workqueue facilities.

## Integration Points
Both ME and TXE hardware backends call these handlers from their threaded interrupt paths. HBM operations, client connect/read/write helpers, notification, DMA map/unmap, and firmware-disconnect response handling all converge here.

## Risks
Header validation and slot accounting are critical; malformed lengths can return `-EBADMSG`, `-ENODATA`, or trigger reset. Extended header parsing must avoid overflows and reject unsupported GSC/vtag combinations. The write handler returns early on the first queue error, which can delay later queued work. Timer reset behavior is intentionally forceful for stalled protocol operations.

## Test/Build Signals
Runtime signals include successful message delivery to user reads, successful writes after flow-control credits, proper HBM dispatch during startup, no corrupted-header logs, and no stall timer resets. Build signals include exported interrupt functions resolving for both hardware backends.
