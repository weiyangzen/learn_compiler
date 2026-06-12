# Research: sources/linux/drivers/scsi/qedi/qedi.h

## Purpose

`qedi.h` is the main private header for the qedi iSCSI offload driver. It defines driver constants, UIO/LL2 rings, queue structures, task and ID maps, tracing records, BDQ buffers, and the top-level `struct qedi_ctx` used as per-adapter state.

## Important APIs/Data Structures

- Constants define driver mode (`QEDI_MODE_NORMAL`, `QEDI_MODE_RECOVERY`, `QEDI_MODE_SHUTDOWN`), task and connection limits, SGL limits, local port range, queue sizes, BDQ sizes, and link states.
- `struct qedi_uio_ctrl`, `struct qedi_rx_bd`, and `struct qedi_uio_dev` describe the user-visible LL2/UIO ring control path.
- `struct iscsi_cid_queue` manages free iSCSI connection IDs and the CID-to-connection table.
- `struct qedi_portid_tbl` tracks local port IDs with a bitmap.
- `struct qedi_itt_map` maps firmware task IDs to protocol ITTs and qedi commands.
- `struct qedi_io_log` records I/O trace metadata for debugfs.
- `struct qedi_ctx` is the adapter root, tying together PCI/QED devices, SCSI host, queues, BDQ, NVM image, CID state, endpoint table, fastpath status blocks, task contexts, workqueues, link state, tracing, boot info, and statistics locking.
- `qedi_get_task_mem()` computes a task context address from a QED task block table.

## Control Flow

The header itself has no runtime flow, but its structures shape most qedi control flow. Probe allocates and initializes `qedi_ctx`; interrupt and worker paths use `qedi_fastpath`, `global_queue`, and `qedi_work`; send paths use task maps and SQ/BDQ fields; debugfs reads tracing and CQ state; recovery uses the flags and work structures.

## Dependencies

The header includes SCSI transport, libiscsi, SCSI host, UIO, QED, LL2, qedi HSI, debug, version, and NVM iSCSI configuration headers. It assumes `struct qedi_endpoint`, `struct qedi_conn`, and `struct qedi_cmd` are provided through related qedi iSCSI headers.

## Integration Points

- `qedi_main.c` owns adapter allocation, global queues, interrupts, LL2/UIO, NVM, boot sysfs, and recovery using these fields.
- `qedi_fw.c` uses task maps, BDQ, tracing, and queue state during send/completion.
- `qedi_debugfs.c` reads `global_queues`, `fp_array`, `io_trace_buf`, and locks from `qedi_ctx`.
- `qedi_fw_api.c` uses `qedi_get_task_mem()` indirectly through callers that pass firmware task contexts.

## Risks

- `struct qedi_ctx` is large and shared across many asynchronous paths; flag and lock discipline is critical.
- Several arrays have fixed protocol limits, including 4096 task entries and 1024 connections per HBA.
- UIO shared memory fields bridge kernel and userspace, so producer/consumer index handling must remain ABI-compatible.
- Task ID, ITT, and active command state must stay synchronized across send, completion, and recovery.

## Test/Build Signals

- Full qedi compilation exercises most type dependencies because this header is included broadly.
- Runtime signals include successful probe, interrupt setup, LL2 operation, UIO registration, SCSI I/O, debugfs tracing, and recovery.
- Structure layout changes should be validated with both normal operation and error recovery because many fields are reused across modes.
