# Research: sources/linux/drivers/scsi/csiostor/csio_mb.c

## Purpose
`csio_mb.c` implements firmware mailbox command construction, submission, interrupt completion, timeout, cancellation, and response parsing for the Chelsio FCoE driver. It also handles selected asynchronous firmware mailbox events such as port link updates and firmware debug/assert messages.

## Important APIs/Data Structures
Command helpers build HELLO, BYE, RESET, PARAMS, LDST, CAPS_CONFIG, PORT, INITIALIZE, IQ/EQ allocation/free, FCoE resource, FCoE link, VNP, FCF, and FCoE statistics mailbox commands. Public mailbox manager APIs include `csio_mb_issue()`, `csio_mb_completions()`, `csio_mb_fwevt_handler()`, `csio_mb_isr_handler()`, `csio_mb_tmo_handler()`, `csio_mb_cancel_all()`, `csio_mbm_init()`, and `csio_mbm_exit()`.

The core data structures are `struct csio_mb`, `struct csio_mbm`, `struct csio_mbm_stats`, firmware command structs from `t4fw_api*.h`, and the hardware mailbox registers `CIM_PF_MAILBOX_CTRL_A` and `CIM_PF_MAILBOX_DATA_A`.

## Control Flow
Mailbox helpers initialize a `struct csio_mb` with `CSIO_INIT_MBP()`, fill firmware command fields in big-endian format, and optionally attach a callback. `csio_mb_issue()` either polls synchronously when no callback is provided or sends asynchronously when a callback exists and interrupts are enabled. It serializes commands with `mbm->mcurrent`; asynchronous commands queue behind an active command and complete through the mailbox interrupt path.

The ISR verifies PL/CIM interrupt causes, clears lower-level then upper-level cause registers, copies mailbox data back to the active `csio_mb`, clears ownership, queues the completion, and enqueues a `CSIO_EVT_MBX` for worker-thread callback processing. Synchronous issue polls ownership at `CSIO_MB_POLL_FREQ` until timeout. Timeout and cancel paths mark firmware return values as timeout or host error and move affected commands to callback queues.

Firmware event handling updates per-port link status, speed, and module type from `FW_PORT_CMD` payloads, and logs firmware debug/assert commands.

## Dependencies
This file depends on Linux delay/jiffies/string helpers, SCSI FC headers, local hardware, lnode, rnode, mailbox, and work-request headers, and Chelsio firmware command definitions. It depends on the hardware lock being held for `csio_mb_issue()` and ISR mailbox state manipulation.

## Integration Points
`csio_init.c` and `csio_lnode.c` allocate mailbox objects from `hw->mb_mempool` and call command helpers. `csio_isr.c` calls `csio_mb_isr_handler()` from non-data and INTx handlers. Hardware event-worker code consumes `CSIO_EVT_MBX` and calls `csio_mb_completions()`. Queue creation uses IQ/EQ mailbox helpers via the work-request layer.

## Risks
Mailbox ownership is a hardware protocol; failing to check owner, message-valid, or clear registers correctly can wedge command submission. Asynchronous issue is rejected if host or hardware interrupts are disabled. Queueing logic is single-current-command and must not lose `mbm->mcurrent` during timeout/interrupt races. All command payloads rely on exact firmware structure size and endian conversions. The IQ allocation helper assigns `fl0size` twice, leaving `fl1size` suspiciously handled; callers should verify this matches firmware expectations.

## Test/Build Signals
Build should validate every firmware command field macro and struct size. Runtime signals include successful HELLO/INITIALIZE/PARAMS/PORT commands during hardware start, queue allocation mailbox success, asynchronous completions delivered through event worker callbacks, timeout counters incrementing on forced firmware nonresponse, port link/module messages from firmware events, and clean cancellation on hardware stop/reset/remove.
