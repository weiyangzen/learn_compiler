# Research: sources/linux/drivers/scsi/elx/efct/efct_unsol.c

## Purpose

`efct_unsol.c` handles unsolicited receive sequences from hardware RQs. It routes FCP command frames to the target stack, handles BLS ABTS frames, sends immediate busy/task-set-full responses when software IO allocation fails, sends BA_RJT for missing abort targets, and forwards non-target frames to the EFC discovery library.

## Important APIs/Data Structures

- `efct_unsolicited_cb()`: entry point from HW RQ completion processing.
- `efct_dispatch_frame()`: classifies FCP/BLS frames, finds target node, and routes to FCP or ABTS handlers.
- `efct_dispatch_fcp_cmd()`: validates FCP_CMND, allocates `struct efct_io`, populates tags/length/priority, and calls SCSI command or TMF receive.
- `efct_node_recv_abts_frame()` and `efct_process_abts()`: allocate an ABTS IO, find the target IO, and submit abort-task TMF or BA_RJT.
- `efct_sframe_common_send()`, `efct_sframe_send_fcp_rsp()`, `efct_sframe_send_task_set_full_or_busy()`: build and send immediate FC frames using the received sequence payload buffer as scratch space.
- Helpers: `efct_node_find()`, `efct_validate_fcp_cmd()`, `efct_populate_io_fcp_cmd()`, `efct_get_flags_fcp_cmd()`, and `efct_dispatch_unsol_tmf()`.

## Control Flow

Hardware RQ completion calls `efct_unsolicited_cb(efct, seq)`. The function first tries `efct_dispatch_frame()`. FCP and BLS frames are target-owned; other frames or failures fall through to `efc_dispatch_frame()` for discovery processing.

For FCP, `efct_dispatch_frame()` extracts S_ID and D_ID, looks up the target node in `efct->lookup` by local port ID plus remote node ID, and calls `efct_dispatch_fcp_cmd()`. That function validates payload size, converts LUN, allocates an EFCT SCSI IO, records `seq->hw_priv` for later EQ/WQ affinity, populates task tags and expected transfer length, then either dispatches a TMF based on `fc_tm_flags` or calls `efct_scsi_recv_cmd()` with flags derived from FCP task attribute and read/write bits. If IO allocation fails, it uses `SEND_FRAME` to return SCSI BUSY or TASK SET FULL without consuming a regular SCSI IO.

For BLS ABTS, the file allocates a SCSI IO to represent the abort request, finds the IO to abort by OX_ID/RX_ID, and submits `EFCT_SCSI_TMF_ABORT_TASK`. If no matching IO exists, it sends BA_RJT through `efct_bls_send_rjt()`.

## Dependencies

This file depends on FC frame and FCP command structures, `efct_hw_sequence_free()` and `efct_hw_send_frame()` from the hardware layer, SCSI APIs from `efct_scsi.c`, IO lookup from `efct_io.c`, xarray node lookup filled by `efct_lio.c`, and EFC discovery fallback through `efc_dispatch_frame()`.

## Integration Points

- `efct_hw_queues.c` calls `efct_unsolicited_cb()` for RQ completions.
- `efct_lio.c` stores `efct_node` objects in `efct->lookup`, which this file uses for target routing.
- `efct_scsi.c` provides IO allocation, command/TMF receive, BA_RJT, and IO free callbacks.
- `efct_hw.c` provides send-frame support for immediate FCP responses.

## Risks

- Sequence ownership is subtle: target-dispatched frames are freed after dispatch, while send-frame responses hold the sequence until the WQ callback frees it.
- Node lookup depends on `efct->lookup` being updated before frames arrive and erased before session teardown permits new IO.
- FCP additional CDB length is rejected; unsupported variants may be dropped without a SCSI response.
- Immediate response construction uses the receive payload buffer as a heap for send-frame context and payload, so bounds checks are critical.
- ABTS handling must balance references on both the manufactured abort IO and the IO being aborted.

## Test/Build Signals

Runtime signals include FCP command receipt, LUN conversion success, correct task attribute/direction flags, busy/task-set-full response when IO allocation fails, TMF dispatch, BA_ACC for abort-task, BA_RJT for missing IO, no leaked RQ sequences, and discovery fallback for non-FCP/non-BLS frames.
