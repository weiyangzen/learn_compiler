# Research: sources/linux/include/linux/qed/iscsi_common.h

## Purpose
`iscsi_common.h` defines the iSCSI/TCP offload firmware ABI for QED. It includes iSCSI PDU header layouts, task contexts, DIF settings, connection offload/update ramrods, CQE/EQE formats, WQEs, unsolicited host queue entries, statistics, error codes, and doorbell data.

## Important APIs/Data Structures
- PDU headers: `struct iscsi_common_hdr`, command, login, logout, data-in/out, R2T, NOP, text, TMF, response, reject, and async message headers.
- Task state: `union iscsi_task_hdr`, storm-specific task aggregation/state contexts, and `struct iscsi_task_context`.
- Connection control: `struct iscsi_conn_offload_params`, `struct iscsi_conn_update_ramrod_params`, `struct iscsi_spe_conn_offload`, `struct iscsi_spe_conn_termination`, `struct iscsi_spe_func_init`, and MAC/statistics ramrods.
- Completion/error reporting: `struct iscsi_cqe_common`, solicited/unsolicited CQEs, `union iscsi_cqe`, `enum iscsi_cqes_type`, `enum iscsi_eqe_opcode`, and `enum iscsi_error_types`.
- Work/queue formats: `struct iscsi_wqe`, `struct iscsi_uhqe`, `struct iscsi_xhqe`, `enum iscsi_wqe_type`, stats structures per storm, and `struct iscsi_db_data`.

## Control Flow
The firmware flow described here starts with function initialization, then connection offload with TCP/iSCSI state, optional connection update for negotiated digest/R2T/immediate-data parameters, WQE/task submission, CQE/EQE completion delivery, and termination or cleanup. Unsolicited PDUs and R2T/data sequencing use separate host queue and task-context fields.

## Dependencies
It depends on common QED HSI concepts such as register pairs, doorbells, storm contexts, and DIF/PI task context. It uses Linux fixed-width and endian-annotated integer types.

## Integration Points
- `qed_iscsi_if.h` exposes client-facing start/acquire/offload/update/destroy operations that feed into these ramrod and task formats.
- `qed_if.h` provides PF parameters for iSCSI queues, timers, task counts, BDQ thresholds, and LL2 out-of-order queue selection.
- LL2 operations are available through the iSCSI public ops for auxiliary traffic and out-of-order handling.

## Risks
- iSCSI PDU structures must match protocol and firmware packing exactly; incorrect field ordering can corrupt login/data/task management.
- TCP state in offload parameters must be coherent at handoff, including sequence numbers, windows, timers, and scaling.
- Error enums and CQE variants need strict dispatch; unsolicited and solicited completions are not interchangeable.
- Digest and DIF flags affect data integrity and must align with negotiated session parameters.

## Test/Build Signals
- Compilation of iSCSI QED clients verifies type availability and bitfield macro use.
- Runtime tests should cover login, normal SCSI command I/O, R2T, immediate data, unsolicited PDUs, digest errors, connection update, clear SQ, and termination.
- Packet-level and storage-level tests are needed because most failures are ABI/semantic rather than syntax errors.
