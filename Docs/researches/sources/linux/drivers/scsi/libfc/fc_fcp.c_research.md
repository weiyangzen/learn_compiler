# Research: sources/linux/drivers/scsi/libfc/fc_fcp.c

## Purpose

`fc_fcp.c` implements libfc's Fibre Channel Protocol SCSI I/O path. It bridges the Linux SCSI midlayer to libfc exchanges by allocating `fc_fcp_pkt` command contexts, sending FCP command/data frames, receiving target data and status, translating completion codes back into `scsi_cmnd->result`, and providing SCSI error-handler callbacks for abort, LUN reset, and host reset.

## Important APIs/data structures

- `struct fc_fcp_internal` is the per-lport private FCP state stored in `lport->scsi_priv`: a packet mempool, `scsi_pkt_queue`, queue lock, and `can_queue` ramping timestamps.
- `struct fc_fcp_pkt` is the central in-flight command object referenced from `libfc_cmd_priv(fsp->cmd)->fsp`; this file manages its refcount, per-packet spinlock, state bits, timer, sequence pointers, transfer counters, status fields, and optional DDP XID.
- Exported SCSI entry points are `fc_queuecommand()`, `fc_eh_abort()`, `fc_eh_device_reset()`, `fc_eh_host_reset()`, `fc_sdev_init()`, `fc_fcp_init()`, and `fc_fcp_destroy()`.
- Internal transport hooks installed on `lport->tt` include default `fcp_cmd_send`, `fcp_cleanup`, and `fcp_abort_io`.
- Recovery helpers include ABTS (`fc_fcp_send_abort()`/`fc_fcp_abts_resp()`), REC (`fc_fcp_rec()`), SRR (`fc_fcp_srr()`), task-management LUN reset (`fc_lun_reset()`), and DDP setup/teardown (`fc_fcp_ddp_setup()`, `fc_fcp_ddp_done()`).

## Control flow

Normal I/O starts in `fc_queuecommand()`: it checks remote-port readiness and local-port queue readiness, allocates an `fc_fcp_pkt`, records SCSI command metadata, derives read/write/control request flags, then calls `fc_fcp_pkt_send()`. `fc_fcp_pkt_send()` links the packet into the lport packet queue and delegates to `lport->tt.fcp_cmd_send()`, defaulting to `fc_fcp_cmd_send()`. The default sender allocates an FC frame, fills the FCP CDB payload and FC header, opens an exchange with `fc_exch_seq_send()`, stores the sequence pointer, and arms a timeout if REC is supported.

Responses enter through `fc_fcp_recv()`. BLS frames are treated as abort responses. XFER_RDY frames drive `fc_fcp_send_data()` for write I/O. FCP data frames drive `fc_fcp_recv_data()`, which validates offsets/CRC, copies payload into the SCSI scatterlist via `fc_copy_buffer_to_sglist()`, and updates transfer progress. FCP status frames drive `fc_fcp_resp()`, which parses response flags, sense data, residuals, TMF responses, and determines whether to complete, wait for late data, or start recovery. Completion funnels through `fc_fcp_complete_locked()` and `fc_io_compl()`, which deletes timers, releases DDP state, removes the packet from the queue, maps libfc status to SCSI host bytes, calls `scsi_done()`, and drops the allocation reference.

Timeout and recovery are layered. `fc_fcp_timeout()` issues REC when supported, completes a status-only underrun if appropriate, or records a timeout for SCSI EH escalation. `fc_fcp_rec_resp()` uses REC state to decide whether to request missing status/data with SRR, keep waiting, quarantine a bad exchange, or abort/retry. SRR responses reset the timer or fall back to recovery. SCSI EH paths locate the in-flight `fc_fcp_pkt`, send ABTS and wait, or issue a LUN reset TMF and then clean matching commands.

## Dependencies

This file depends on Linux SCSI core types (`Scsi_Host`, `scsi_cmnd`, `scsi_device`), scatterlists, timers, spinlocks, mempools, slab caches, and per-CPU statistics. It uses libfc exchange/sequence APIs (`fc_exch_seq_send()`, `fc_seq_send()`, `fc_seq_exch_abort()`, `fc_exch_done()`), frame helpers, FC/FCP protocol structs from `<scsi/fc/...>`, and internal helpers from `fc_encode.h` and `fc_libfc.h`.

## Integration points

The SCSI host template calls `fc_queuecommand()` and the EH callbacks. Low-level drivers can override `lport->tt.fcp_cmd_send`, `ddp_setup`, `ddp_done`, `fcp_cleanup`, and `fcp_abort_io`, and can expose sequence offload or scatter-gather frame support through lport fields. Remote-port private data (`fc_rport_libfc_priv`) supplies timeout values and REC/SRR capability flags. Local-port reset/linkdown paths call FCP cleanup to terminate outstanding I/O.

## Risks

The file is highly concurrency-sensitive: packets are protected by both queue and packet locks, refs are held by exchanges, timers, EH, and callbacks, and several paths intentionally drop and reacquire locks. REC/SRR/ABTS races can complete exchanges while SCSI EH or timers are also acting. CRC and residual handling can turn partial data into retry, parity, or underrun results, so small protocol mistakes can surface as data-integrity or retry storms. Queue-depth ramping reacts to allocation failures and queue-full conditions, which can hide deeper resource issues.

## Test/build signals

Build coverage requires `libfc` with SCSI and FC transport headers. Functional signals include successful module initialization of the FCP slab cache, clean `fc_fcp_init()`/`fc_fcp_destroy()` with no leaked packet warning, SCSI I/O completion through `scsi_done()`, correct `can_queue` behavior under allocation pressure, REC/SRR-capable timeout recovery, ABTS completion in `fc_eh_abort()`, and LUN/host reset success paths. Runtime counters such as `FcpPktAllocFails`, `FcpPktAborts`, `FcpFrameAllocFails`, `InvalidCRCCount`, and SCSI host results are the main observable diagnostics.
