# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_io.c

## Purpose
Implements the bnx2fc FCoE initiator I/O manager. It allocates and recycles per-exchange command objects, builds firmware task contexts and buffer descriptor tables, submits SCSI/FCP work to offloaded targets, handles SCSI error-handler abort/reset flows, and translates firmware completions back into SCSI mid-layer completions.

## Important APIs/Data Structures
Primary entry points are `bnx2fc_queuecommand`, `bnx2fc_post_io_req`, `bnx2fc_process_scsi_cmd_compl`, `bnx2fc_eh_abort`, `bnx2fc_eh_device_reset`, `bnx2fc_eh_target_reset`, `bnx2fc_initiate_abts`, `bnx2fc_initiate_cleanup`, `bnx2fc_process_abts_compl`, `bnx2fc_process_cleanup_compl`, `bnx2fc_process_tm_compl`, and `bnx2fc_cmd_mgr_alloc/free`. Core data includes `struct bnx2fc_cmd_mgr`, `struct bnx2fc_cmd`, `struct io_bdt`, `struct bnx2fc_mp_req`, firmware `struct fcoe_task_ctx_entry`, FCP command/response payloads, and the per-command `req_flags` bitset such as `BNX2FC_FLAG_IO_COMPL`, `BNX2FC_FLAG_ISSUE_ABTS`, `BNX2FC_FLAG_ISSUE_CLEANUP_REQ`, and `BNX2FC_FLAG_EH_ABORT`.

## Control Flow
Normal I/O starts in `bnx2fc_queuecommand`, which validates remote-port readiness, checks the offloaded session, locks the target, allocates a per-CPU command from `bnx2fc_cmd_alloc`, and calls `bnx2fc_post_io_req`. Posting records the SCSI command, sets read/write flags and lport statistics, DMA-maps the scatterlist into firmware buffer descriptors, initializes the task context, optionally arms a timeout, enqueues the command on `active_cmd_queue`, writes an SQ entry, and rings the target doorbell. Firmware completions arrive through `bnx2fc_process_scsi_cmd_compl`, which cancels the timeout, parses FCP response and sense data, removes the command from the active queue, unmaps DMA, sets SCSI result/residual/retry delay state, calls `scsi_done`, and drops the command reference.

Timeout and recovery flow is flag-driven. `bnx2fc_cmd_timeout` may issue ABTS, initiate cleanup after ABTS timeout, send RRQ after abort accept, or invoke ELS callbacks. `bnx2fc_eh_abort` removes an I/O from the active queue, moves it to `io_retire_queue`, initiates ABTS, waits for completion, and falls back to firmware cleanup if abort completion does not arrive. Device and target resets use `bnx2fc_initiate_tmf`, wait for task-management completion, then ABTS matching active commands. Cleanup and ABTS completions coordinate with `abts_done` and `cleanup_done` completions to avoid double completion.

## Dependencies
Depends on bnx2fc driver definitions from `bnx2fc.h`, libfc/fcoe types, SCSI mid-layer APIs, DMA mapping/coherent allocation APIs, Linux timers and delayed work, krefs, spinlocks, atomics, completions, scatterlist helpers, endian conversion helpers, and firmware HSI structures such as `fcoe_bd_ctx` and `fcoe_task_ctx_entry`.

## Integration Points
`bnx2fc_queuecommand` and the error-handler reset/abort functions are wired into the SCSI host template outside this file. Target/session state and queues are owned by `struct bnx2fc_rport` initialized in `bnx2fc_tgt.c`. Firmware SQ/CQ task-context initialization and doorbell helpers are provided by the hardware path. ELS/RRQ/SRR helpers connect this file to the libfc exchange-management side, while completions are called by the bnx2fc CQ processing path.

## Risks
The main risks are race conditions between timeout work, firmware completion, SCSI error handling, and target flush. Correctness relies on precise `req_flags` transitions and balanced kref drops, especially when ABTS, cleanup, and late normal completions race. DMA map/unmap balance is important when BD creation fails or completions are synthetic. The BD split logic must not exceed firmware limits, and retry-delay parsing must mask scope/qualifier bits correctly to avoid excessive target throttling.

## Test/Build Signals
Build requires the bnx2fc driver and its FCoE/libfc dependencies. Useful validation includes normal read/write I/O, zero-length/control commands, large scatterlists that force BD splitting, SCSI CHECK CONDITION sense handling, TASK SET FULL/BUSY retry-delay behavior, command timeout ABTS, ABTS timeout cleanup, LUN and target resets, session flush during active I/O, and unload while delayed work or retire-queue commands exist.
