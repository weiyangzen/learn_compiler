# Research: sources/linux/drivers/scsi/elx/efct/efct_scsi.c

## Purpose

`efct_scsi.c` is the mid-layer between LIO/unsolicited FCP handling and EFCT hardware IO submission. It allocates SCSI software IOs, builds hardware SGLs, manages pending IO dispatch when HW IOs are scarce, translates hardware completions into EFCT SCSI statuses, sends read/write/status/TMF/BLS responses, and issues target aborts.

## Important APIs/Data Structures

- `efct_scsi_io_alloc()`, `_efct_scsi_io_free()`, `efct_scsi_io_free()`, `efct_scsi_io_complete()`: software IO lifetime and active-node list handling.
- `efct_target_io_cb()`: common FCP target completion callback that maps SLI WCQE status to `enum efct_scsi_io_status`.
- `efct_scsi_build_sgls()`: initializes HW SGEs and copies software SGL entries into HW SGLs.
- Dispatch path: `efct_scsi_io_dispatch()`, `efct_scsi_io_dispatch_abort()`, `efct_scsi_check_pending()`, `efct_scsi_dispatch_pending()`, `efct_scsi_io_dispatch_hw_io()`, `efct_scsi_io_dispatch_no_hw_io()`.
- Data/status APIs: `efct_scsi_send_rd_data()`, `efct_scsi_recv_wr_data()`, `efct_scsi_send_resp()`.
- TMF/BLS/abort APIs: `efct_scsi_send_tmf_resp()`, `efct_bls_send_rjt()`, `efct_scsi_tgt_abort_io()`.
- Uses `struct efct_io`, `struct efct_hw_io`, `struct efct_scsi_sgl`, `struct efct_scsi_cmd_resp`, and xport pending-list counters.

## Control Flow

Command allocation begins with `efct_scsi_io_alloc()`, which takes an IO from the pool, initializes its kref, records the target node, increments the node kref, marks it as a target SCSI IO, and links it onto `node->active_ios`. Freeing removes it from that list, releases the node kref, and returns it to the IO pool.

Data and response operations set up `io->hio_type`, callbacks, FCP target parameters, WQ steering, low-latency flags, transfer lengths, residual handling, and response SGLs. They then call `efct_scsi_io_dispatch()`. If an IO already owns a HW IO, dispatch submits another phase on the same exchange. Otherwise it either queues behind existing pending IOs, allocates a new HW IO, or puts the IO on `xport->io_pending_list` until completions call `efct_scsi_check_pending()`.

Pending dispatch preserves ordering and special-cases abort IOs, which do not need their own HW IO but may need to wait until the IO being aborted has a HW IO. Failed dispatch is converted into a later callback through `efct_hw_async_call()` with a NOP mailbox completion context.

Completions from hardware enter `efct_target_io_cb()`, update `io->transferred`, map WCQE status/ext-status to EFCT SCSI status, set completion flags including auto-response sent, invoke the saved target callback, and then drains pending IOs. Status responses build FCP response buffers with residual and sense data. TMF responses either send BA_ACC for abort-task or build FCP response info. Abort submission allocates a separate software IO, points it at the IO to abort, and routes through `efct_hw_io_abort()`.

## Dependencies

This file depends on `efct_driver.h`, `efct_hw.h`, `efct_io.h` through included driver headers, SLI status constants and WQE builders, FC/FCP response structures, Linux krefs/lists/atomics, and the xport pending-list fields. It calls hardware functions from `efct_hw.c`, software pool functions from `efct_io.c`, and is called by LIO and unsolicited-frame code.

## Integration Points

- `efct_lio.c` calls read/write/status/TMF/abort APIs and receives completion callbacks.
- `efct_unsol.c` allocates IOs, sends FCP commands to LIO, sends BA_RJT for missing abort targets, and relies on this file for ABTS/TMF handling.
- `efct_hw.c` invokes callbacks saved by this file after WQ and abort completions.
- `efct_xport.c` initializes pending-list state consumed by this dispatch layer.

## Risks

- Pending-list ordering and recursion guard are central to avoiding starvation or recursive dispatch loops.
- Residual handling mutates the last SGL entries for overrun conditions; invalid `sgl_count` or residual values can underflow pointer movement.
- Abort IOs bypass normal `efct_scsi_io_free()` and call `efct_io_pool_io_free()` directly after releasing the referenced IO; this path must stay aligned with allocation semantics.
- Auto-response flags determine whether LIO frees commands immediately or sends explicit status; mismatches can double-send or leak commands.
- Completion status mapping must stay in sync with SLI status definitions.

## Test/Build Signals

Build should verify callback signatures against `efct_hw_done_t` and `efct_scsi_io_cb_t`. Runtime tests should include read, write, zero-length read, check-condition status, residual underflow/overflow, SGL chunking, HW IO exhaustion/pending drain, ABTS abort, missing-IO BA_RJT, and reset/shutdown completions.
