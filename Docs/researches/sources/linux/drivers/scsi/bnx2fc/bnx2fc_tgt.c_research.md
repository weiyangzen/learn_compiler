# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_tgt.c

## Purpose
Manages bnx2fc offloaded FCoE target sessions. It reacts to libfc remote-port events, allocates per-target firmware queue resources and connection IDs, drives session offload/enable/upload/destroy requests, flushes in-flight I/O during teardown, and maps target doorbells.

## Important APIs/Data Structures
Public entry points are `bnx2fc_rport_event_handler`, `bnx2fc_tgt_lookup`, and `bnx2fc_flush_active_ios`. Important internal helpers include `bnx2fc_offload_session`, `bnx2fc_upload_session`, `bnx2fc_init_tgt`, `bnx2fc_alloc_conn_id`, `bnx2fc_free_conn_id`, `bnx2fc_alloc_session_resc`, and `bnx2fc_free_session_resc`. The main data structure is `struct bnx2fc_rport`, which carries the libfc `rport`/`rdata`, target queues, flags, queue indexes, DMA memory for SQ/CQ/RQ/XFERQ/CONFQ/LCQ/ConnDB, PBLs, doorbell templates, wait queues, and timers.

## Control Flow
On `RPORT_EV_READY`, the handler filters out directory-server, non-FCP, and non-target ports, then serializes offload under `hba->hba_mutex`. `bnx2fc_offload_session` initializes the target, allocates session DMA resources, sends a session offload request, waits for `BNX2FC_FLAG_OFLD_REQ_CMPL`, retries limited context-allocation failures, maps the doorbell, sends enable, and marks the session ready if firmware reports enabled. On `RPORT_EV_LOGO`, `RPORT_EV_FAILED`, or `RPORT_EV_STOP`, it clears session readiness, sends disable, waits, flushes active I/O, sends destroy if disable succeeded, waits again, frees DMA resources, releases the connection ID, decrements the HBA offload count, and wakes link-down waiters when the last session is gone.

`bnx2fc_flush_active_ios` locks the target, marks flush in progress, walks `active_cmd_queue`, `active_tm_queue`, `els_queue`, and `io_retire_queue`, cancels timers, completes waiters, invokes ELS callbacks, and either starts firmware cleanup or synthesizes cleanup completion if disable failed. It then waits for `num_active_ios` to drain before clearing the flush marker.

## Dependencies
Depends on bnx2fc core definitions, libfc remote-port state and event callbacks, SCSI/FCP role flags, DMA coherent allocation, PCI device DMA context, wait queues, timers, mutexes, spinlocks, atomics, and firmware queue/doorbell structures. It calls firmware request helpers such as session offload, enable, disable, destroy, cleanup, and doorbell mapping helpers defined elsewhere in the bnx2fc driver.

## Integration Points
This file is the bridge between libfc discovery/login state and bnx2fc firmware session state. `bnx2fc_io.c` consumes initialized target queues, flags, SQ credits, and session readiness when submitting I/O. HBA-level state such as `tgt_ofld_list`, `next_conn_id`, `num_ofld_sess`, and `shutdown_wait` is shared with the broader bnx2fc adapter code. Firmware completion handlers must set the offload/upload flags that wake the waits started here.

## Risks
Teardown is sensitive because it must coordinate libfc remote-port deletion, firmware disable/destroy, active I/O cleanup, and command reference release. If firmware disable fails or times out, cleanup is partly synthetic, increasing risk of stale firmware context. Connection-ID allocation depends on correct locking around `tgt_ofld_list`. DMA allocation failures leave partially initialized sessions and must be fully unwound. Timer paths fake completions, so callers must treat success flags rather than wait completion alone as authoritative.

## Test/Build Signals
Build depends on the bnx2fc module and libfc/FCoE support. Functional signals include target login offload/enable, repeated ADISC-ready events against an already enabled target, offload context-allocation retry, target logout and failed-port upload, active I/O flush under link-down, disable failure handling, connection-ID exhaustion, and driver unload with active offloaded sessions.
