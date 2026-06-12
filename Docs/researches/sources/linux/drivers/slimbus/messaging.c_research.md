# Research: sources/linux/drivers/slimbus/messaging.c

## Purpose
Implements SLIMbus messaging transactions, transaction-id allocation/response handling, synchronous transfer waiting, value/information element read/write helpers, and runtime PM voting around transfers.

## Important APIs/Data Structures
Exported APIs are `slim_msg_response`, `slim_alloc_txn_tid`, `slim_free_txn_tid`, `slim_do_transfer`, `slim_xfer_msg`, `slim_read`, `slim_readb`, `slim_write`, and `slim_writeb`. Important data structures are `struct slim_controller`, `struct slim_msg_txn`, and `struct slim_val_inf`.

## Control Flow
Transfers optionally take a runtime-PM vote unless they are part of a clock-pause sequence. Transactions needing TIDs allocate one from the controller IDR, assign a stack completion for synchronous callers, invoke the controller `xfer_msg` callback, then wait for completion when needed. Controller drivers deliver responses through `slim_msg_response`, which finds the transaction by TID, copies reply data into the caller buffer, completes the waiter, frees the TID, and releases PM. Value/information helpers validate offsets, byte counts, buffers, and message code, compute slice size, adjust payload length, and call `slim_do_transfer`.

## Dependencies
Depends on SLIMbus internal message macros, IDR-protected transaction tables, spinlocks, completions, PM runtime, controller `xfer_msg`, and clock scheduler state.

## Integration Points
Controller drivers call `slim_msg_response` when hardware receives replies and provide `xfer_msg` for outbound transfers. SLIMbus client drivers call read/write or `slim_xfer_msg` to access value/information elements.

## Risks
PM votes are released in different places depending on whether a response-bearing TID exists; timeout and TX-only paths must stay balanced. `slim_alloc_txn_tid` currently returns success with `txn->tid` set and uses TID range 1 to `SLIM_MAX_TIDS - 1`. Sanity checks cap value/information transfers at 16 bytes and offset below `0xC00`. Late or unknown responses are ignored, while invalid response buffers log errors.

## Test/Build Signals
Build with `CONFIG_SLIMBUS`. Runtime coverage should include TX-only and response transactions, TID exhaustion, timeout cleanup, asynchronous caller-provided completions, clock-pause messages, invalid value/info parameters, `slim_read/write/readb/writeb`, and PM runtime balance.
