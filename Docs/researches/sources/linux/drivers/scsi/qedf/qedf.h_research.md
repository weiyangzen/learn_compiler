# Research: sources/linux/drivers/scsi/qedf/qedf.h

## Purpose

`qedf.h` is the central private header for the QLogic/Cavium FCoE offload driver. It defines driver-wide constants, core state containers, command/task bookkeeping, queue geometry, debug integration, and prototypes shared by the listed implementation files. The file ties the Linux SCSI/libfc/libfcoe model to QED FCoE firmware-facing task and queue objects.

## Important APIs and Data Structures

- `struct qedf_ctx` is the adapter context. It owns the `fcoe_ctlr`, `fc_lport`, PCI/QED handles, link/DCBX/VLAN state, workqueues, global queues, BDQ buffers, task memory, command manager, debug context, GRC dump buffer, I/O trace ring, stats, and flush mutex.
- `struct qedf_rport` represents an offloaded remote port/session. It tracks rport readiness/reset flags, QED handles, send queue producer/consumer state, free SQEs, active I/O counters, source id, and peer list linkage.
- `struct qedf_ioreq` is the per-task exchange object for SCSI I/O, task management, ABTS, ELS, cleanup, and sequence cleanup. It contains the XID, SCSI command pointer, command type/state/flags, `kref`, timers/completions, firmware task pointers, BD table, sense buffer, middle-path buffers, callback fields, CPU tracing, and sequence recovery offsets.
- `struct qedf_cmd_mgr` owns the fixed `FCOE_PARAMS_NUM_TASKS` array of `qedf_ioreq` objects and the parallel `io_bdt` DMA descriptor pool.
- `struct qedf_mp_req` holds request/response buffers, DMA descriptors, and FC headers for ELS and task-management middle-path commands.
- `struct qedf_dbg_ctx`, `struct qedf_io_log`, `struct qedf_fastpath`, `struct global_queue`, and `struct qedf_bdq_buf` define support state used by debugfs, tracing, CQ processing, and unsolicited receive buffers.
- Inline helpers include `qedf_priv()` for `scsi_cmnd` private storage, `qedf_get_task_mem()` for QED task-context lookup, and `qedf_stop_all_io()` for debug/error stop gating.

## Control Flow

This header does not execute control flow directly, but it defines the state machine vocabulary used by the implementation files:

- `cmd_type` differentiates SCSI, TMF, ABTS, ELS, cleanup, and sequence-cleanup tasks.
- `QEDF_CMD_*` bits guard outstanding, abort, cleanup, SRR, dirty, and error-completion states.
- `QEDFC_CMD_ST_*` atomic states track inactive, I/O active, abort, cleanup, RRQ, TMF, drain, cleaned, and ELS-active phases.
- `qedf_ctx` flags such as `QEDF_UNLOADING`, `QEDF_DRAIN_ACTIVE`, `QEDF_LL2_STARTED`, `QEDF_GRCDUMP_CAPTURE`, and `QEDF_DBG_STOP_IO` gate queueing, link/FIP handling, debug behavior, and recovery.

## Dependencies

`qedf.h` depends on libfcoe, libfc, Fibre Channel protocol headers, SCSI tag queueing, QED common/FCoE/LL2 interfaces, `qedf_hsi.h`, `qedf_dbg.h`, firmware helper declarations in `drv_fcoe_fw_funcs.h`, and the driver version header. The dependency ordering explicitly requires `qedf_hsi.h` before QED includes.

## Integration Points

The prototypes declared here connect the listed files:

- `qedf_attr.c` consumes `qedf_ctx` fields and exports host/sysfs attributes.
- `qedf_dbg.c`, `qedf_dbg.h`, and `qedf_debugfs.c` use `qedf_dbg_ctx`, `qedf_io_log`, stats fields, and debug flags.
- `qedf_fip.c` uses `qedf_ctx`, `fip_vlan`, LL2 state, VLAN/link fields, and libfcoe callbacks.
- `qedf_els.c` and `qedf_io.c` share `qedf_ioreq`, `qedf_rport`, command manager APIs, middle-path helpers, cleanup/abort/REC/SRR hooks, and CQE handlers.
- External integration is through SCSI host queueing, libfc rport/lport handling, libfcoe FIP control, QED firmware operations, debugfs, and sysfs.

## Risks

- The fixed task pool and many state bits require strict reference-count and flag ordering; stale `fcport` or `sc_cmd` pointers are explicitly anticipated by implementation code.
- Several constants encode firmware or hardware limits, including `QEDF_MAX_BDS_PER_CMD`, `NUM_RW_TASKS_PER_CONNECTION`, queue sizes, and BDQ geometry. Drift from firmware layout would break fast-path I/O.
- `qedf_ioreq` is reused across commands, so stale flags, DMA state, callback pointers, or command-private backpointers can cause double completion or leaks.
- The header exposes many global module parameters and externs, so build coverage must include all translation units that provide them.

## Test/Build Signals

- Compile signals are strongest: all listed C files include this header and depend on matching prototypes, struct fields, and firmware helper types.
- Runtime signals include successful SCSI queuecommand/completion, ABTS/cleanup/TMF paths, FIP VLAN discovery, debugfs reads, and sysfs GRC dump operations.
- Debug counters in `qedf_ctx` and `qedf_io_log` can reveal mismatches in queue accounting, active I/O reference lifetimes, SGE path selection, and stop-on-error behavior.
