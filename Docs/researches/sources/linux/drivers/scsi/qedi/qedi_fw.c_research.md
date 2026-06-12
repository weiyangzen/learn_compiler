# Research: sources/linux/drivers/scsi/qedi/qedi_fw.c

## Purpose

`qedi_fw.c` is the qedi firmware command and completion path. It submits iSCSI PDUs and SCSI commands to firmware, rings submission doorbells, maps and unmaps SCSI scatterlists, processes completion queue entries, completes PDUs back into libiscsi, and drives cleanup/TMF recovery.

## Important APIs/Data Structures

- Send APIs: `qedi_send_iscsi_login()`, `qedi_send_iscsi_logout()`, `qedi_send_iscsi_tmf()`, `qedi_send_iscsi_text()`, `qedi_send_iscsi_nopout()`, and `qedi_iscsi_send_ioreq()`.
- Completion API: `qedi_fp_process_cqes()` dispatches solicited, unsolicited, dummy, and cleanup CQEs.
- Cleanup APIs: `qedi_cleanup_all_io()`, `qedi_clearsq()`, and `qedi_iscsi_cleanup_task()`.
- DMA/SGL helpers: `qedi_map_scsi_sg()`, `qedi_split_bd()`, `qedi_iscsi_map_sg_list()`, and `qedi_iscsi_unmap_sg_list()`.
- Completion handlers translate firmware CQEs into libiscsi PDUs for login, text, logout, TMF, NOP-In, async, reject, and SCSI responses.
- `qedi_trace_io()` records request/response metadata into the circular trace buffer.

## Control Flow

Transmit flow starts with a libiscsi task. The send function allocates a qedi task ID, clears the firmware task context, fills a protocol header and SGL parameters, updates the ITT map, obtains a send-queue index, calls a `qedi_fw_api.c` initializer, adds the command to the active list when a response is expected, and rings the doorbell. SCSI I/O additionally maps DMA SGEs and classifies them as cached, fast, or slow.

Receive flow starts from `qedi_fp_process_cqes()`. It validates the CQE type, resolves the firmware connection ID to `qedi_conn`, checks digest errors, finds the owning task for solicited CQEs, and dispatches by opcode. SCSI completions unmap DMA, build an iSCSI response header, handle check-condition sense data and firmware underrun bits, remove the command from the active list, optionally trace the response, and call `__iscsi_complete_pdu()`.

Cleanup flow uses firmware cleanup WQEs for tasks and waits on connection wait queues for cleanup completions. Abort TMFs first clean up the referenced I/O, then send the TMF needed by libiscsi; LUN and target resets can trigger broader cleanup after TMF response.

## Dependencies

The file depends on libiscsi task/session locking, SCSI DMA mapping, qedi connection and command structures from qedi headers, the QED operation table (`qedi_ops`), firmware context builders from `qedi_fw_api.c`, and protocol header definitions from the QED iSCSI HSI.

## Integration Points

- Called by the qedi iSCSI transport implementation for task transmit and cleanup.
- Called by fastpath completion workers queued from the main interrupt/CQ handling path.
- Uses task ID allocation, ITT mapping, SQ allocation, and connection recovery helpers declared in `qedi_gbl.h` and implemented elsewhere in qedi.
- Feeds debugfs `io_trace` through `qedi_trace_io()`.
- Uses `qedi_do_not_recover` from debugfs builds to alter abort cleanup behavior for diagnostics.

## Risks

- Active command list accounting is central; missed list removal or double removal can desynchronize `active_cmd_count` and recovery cleanup.
- Several paths allocate task IDs before initializer failure; callers must ensure task IDs and mappings are reclaimed on failures outside this file's immediate return path.
- SGL mapping relies on page alignment and maximum BD limits; incorrect slow-path classification can misprogram firmware.
- Completion handlers hold libiscsi session locks while completing PDUs, so lock ordering with qedi connection locks is sensitive.
- Cleanup waits use fixed timeouts and escalate to device-missing/drain behavior, which can affect all sessions on the host.

## Test/Build Signals

- Build success validates linkage with `qedi_fw_api.c`, qedi global declarations, and QED HSI types.
- Runtime smoke signals are successful login/logout, text negotiation, NOP keepalive, read/write I/O, and clean module unload.
- Error-path signals include TMF aborts, LUN reset, connection recovery, digest-error induced `iscsi_conn_failure()`, and cleanup CQE handling.
