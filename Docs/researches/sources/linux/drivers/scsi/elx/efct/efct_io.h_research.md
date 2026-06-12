# Research: sources/linux/drivers/scsi/elx/efct/efct_io.h

## Purpose

`efct_io.h` defines the software IO object used above the hardware exchange layer. It connects FC task tags, hardware IOs, SGLs, target-core private state, callbacks, abort/BLS/TMF state, and response buffers into one per-command structure shared by SCSI, LIO, unsolicited-frame, and IO-pool code.

## Important APIs/Data Structures

- Logging helpers: `EFCT_LOG_ENABLE_IO_ERRORS()` and `io_error_log()`.
- Constants: `SCSI_CMD_BUF_LENGTH`, `SCSI_RSP_BUF_LENGTH`, and `EFCT_NUM_SCSI_IOS`.
- `enum efct_io_type`: software IO purposes: normal IO, ELS, CT, CT response, BLS response, abort.
- `enum efct_els_state`: ELS request/abort lifecycle states.
- `struct efct_io`: central software command object with EFCT/node back-pointers, active/pending list links, kref, task tags, SGL fields, `struct efct_scsi_tgt_io`, expected length, HW private context, HW IO pointer, transfer counters, WQ steering, target callbacks, abort/BLS callbacks, TMF fields, initiator/target role flags, HW IO params, response DMA, timeout, CS_CTL, free flag, and app ID.
- `struct efct_io_cb_arg`: small status/ext-status/application callback payload.
- Pool API prototypes: create/free/allocate/free software IOs and find target IO by tags.

## Control Flow

The header models an IO as a bridge between frame receive and hardware submission. `efct_unsol.c` fills initiator task tag, expected length, priority, and sequence state from incoming FCP frames. `efct_lio.c` fills target-core state and maps backend scatterlists into `io->sgl`. `efct_scsi.c` chooses `hio_type`, callbacks, WQ steering, and `iparam`, then dispatches to the hardware layer. Completion paths update callback state, transfer counts, and krefs before returning the IO to the pool.

## Dependencies

`efct_io.h` includes `efct_lio.h`, which includes `efct_scsi.h` and target-core headers. The structure also refers to `struct efct`, `struct efct_node`, `struct efct_hw_io`, `struct efct_scsi_sgl`, `union efct_hw_io_param_u`, callback types from `efct_scsi.h`, Linux `list_head` and `kref`, and DMA buffer descriptors from the EFCT driver environment.

## Integration Points

- Implemented by `efct_io.c`.
- Allocated and freed through `efct_scsi.c` and LIO release paths.
- Populated by `efct_unsol.c` for FCP commands and ABTS.
- Consumed by `efct_lio.c` for target-core command execution.
- Holds `hio` from `efct_hw.c`, making software and hardware lifetimes interdependent.

## Risks

- The include chain is circular in concept: IO embeds LIO target state while LIO depends on SCSI/IO callbacks. Header changes can easily introduce compile-order issues.
- `struct efct_io` has many fields reused across different IO types; every allocation path must reset the relevant subset.
- Kref, active-list membership, pool free state, and HW IO free state must remain consistent to avoid double completion or use-after-free.
- Callback fields are cleared before invocation in several paths; callers must not assume callbacks persist after dispatch.

## Test/Build Signals

Compile tests should validate all forward declarations and type dependencies. Runtime signals include correct software IO reuse, no stale callback invocations, stable active/pending list accounting, successful response-buffer DMA use, and correct ABTS/TMF behavior with active IO references.
