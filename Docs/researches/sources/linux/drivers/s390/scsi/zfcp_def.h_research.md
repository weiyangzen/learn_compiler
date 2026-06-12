# Research: sources/linux/drivers/s390/scsi/zfcp_def.h

## Purpose

`zfcp_def.h` is the central object model for the zfcp driver. It defines shared status flags, ERP action types and steps, adapter/port/unit/LUN state containers, latency accounting, memory pool groups, and the base FSF request object used by command submission and completion.

## Important APIs and Data Structures

Important status macros include common object flags such as `ZFCP_STATUS_COMMON_RUNNING`, `ZFCP_STATUS_COMMON_ERP_FAILED`, `ZFCP_STATUS_COMMON_UNBLOCKED`, and `ZFCP_STATUS_COMMON_OPEN`, plus adapter, port, and FSF request-specific flags. `enum zfcp_erp_act_type` and `enum zfcp_erp_steps` describe the recovery state machine.

The primary structures are `struct zfcp_adapter`, `struct zfcp_port`, `struct zfcp_unit`, `struct zfcp_scsi_dev`, `struct zfcp_erp_action`, `struct zfcp_adapter_mempool`, and `struct zfcp_fsf_req`. Inline helpers `sdev_to_zfcp()`, `zfcp_scsi_dev_lun()`, `zfcp_adapter_multi_buffer_active()`, and `zfcp_fsf_req_is_status_read_buffer()` provide common conversions and predicates.

## Control Flow

The header itself has minimal control flow, but its structures define how the driver runs. An adapter owns QDIO queues, request tracking, debug buffers, diagnostics, ERP queues, port lists, FC generic service ports, work items, and SCSI host state. Ports own remote-port state and recovery actions. SCSI devices carry zfcp-private LUN handles and per-LUN ERP actions. FSF requests carry a QDIO request descriptor, QTCB, completion, timer, callback, and optional ERP action link.

## Dependencies

The file includes Linux block, SCSI, FC transport, ccw, debug, scatterlist, timer, mempool, and sysinfo headers. It depends directly on `zfcp_fsf.h`, `zfcp_fc.h`, and `zfcp_qdio.h`, which means it sits at the root of a dense include graph.

## Integration Points

All listed implementation files use this header directly or indirectly. ERP manipulates the status flags and embedded `zfcp_erp_action` objects. FSF allocates, fills, sends, completes, and frees `struct zfcp_fsf_req`. QDIO updates `adapter->qdio` and adapter queue state. FC discovery uses `struct zfcp_port` and adapter work items. Diagnostics attach through `adapter->diagnostics`.

## Risks

Status flags are shared across adapter, port, and LUN layers; incorrect propagation can leave child objects unblocked while parents are failed, or vice versa. Many fields are protected by different locks, including `port_list_lock`, `erp_lock`, `abort_lock`, QDIO locks, and SCSI host locks. Include ordering is fragile because this header includes other zfcp headers that also refer back to zfcp types.

## Test and Build Signals

Build signals are successful compilation of all zfcp translation units and no type-size mismatches in embedded structures. Runtime signals include correct adapter bring-up, port discovery, LUN open, SCSI I/O completion, ERP recovery, and debug trace correlation by request ID. Lockdep and KASAN are useful for validating the ownership and lifetime expectations encoded in these structures.
