# Research: sources/linux/drivers/scsi/qedf/drv_fcoe_fw_funcs.c

## Purpose
`drv_fcoe_fw_funcs.c` provides QEDF firmware helper routines that initialize FCoE task contexts and send queue entries for initiator read/write, midpath/unsolicited, abort, cleanup, and sequence-recovery tasks. It translates driver-level `fcoe_task_params` and SCSI SGL metadata into HSI context fields consumed by QLogic/Cavium firmware.

## Important APIs/Data Structures
- `init_common_sqe()` zeros a `struct fcoe_wqe`, sets the request type, and records the task id.
- `init_initiator_rw_fcoe_task()` initializes the multi-storm `fcoe_task_context` for read/write FCP initiator I/O, sense/rsp buffer placement, SGL mode, data size, task type, retry id, command payload, CQ number, connection cid, and device type.
- `init_initiator_midpath_unsolicited_fcoe_task()` initializes Tx/Rx SGL context, midpath FC header parameters, CQ/cid/task metadata, SQE burst length, number of SGEs, and SGL mode.
- `init_initiator_abort_fcoe_task()`, `init_initiator_cleanup_fcoe_task()`, and `init_initiator_sequence_recovery_fcoe_task()` initialize simple SQEs for ABTS, exchange cleanup, and sequence recovery.
- `FCOE_RX_ID` is set to `0xFFFFu` for new exchange context initialization.

## Control Flow
Read/write initialization preserves `ctx->ystorm_ag_context.byte0`, clears the rest of the context, determines slow versus fast SGL mode with `scsi_is_slow_sgl()`, chooses Tx or Rx I/O size by task type, then fills Ystorm, Tstorm, Ustorm, and Mstorm context fields. Write tasks initialize Ystorm Tx SGL state and Mstorm Tx SGL metadata; read tasks initialize Tstorm/Mstorm Rx state. The function then initializes a `SEND_FCOE_CMD` SQE.

Midpath initialization similarly clears the context while preserving the Ystorm aggregate byte, fills Ystorm Tx SGL and header parameters, Mstorm Rx SGL and FC-header placement flag, Tstorm read/write metadata, Ustorm CQ metadata, then initializes a `SEND_FCOE_MIDPATH` SQE with burst length, SGE count, and fast SGL mode. The abort/cleanup/recovery helpers only set the SQE request type and task id, with sequence recovery also writing the desired updated offset.

## Dependencies
- Includes `drv_fcoe_fw_funcs.h` and `drv_scsi_fw_funcs.h`.
- Uses HSI types and field macros from QEDF/QED headers, including `struct fcoe_task_context`, storm context structs, `struct fcoe_wqe`, `SET_FIELD`, request-type enums, task-type enums, and SGL mode constants.
- Uses endian conversion helpers such as `cpu_to_le16()` and `cpu_to_le32()`.

## Integration Points
- Built into `qedf.o` by the sibling Makefile.
- Called by QEDF I/O paths when preparing firmware contexts before posting work queue entries.
- Delegates generic SCSI SGL encoding to `init_scsi_sgl_context()` and slow-SGL classification to `scsi_is_slow_sgl()`.
- Consumes FCP command payload and FC midpath header data prepared by higher QEDF layers.

## Risks
- Firmware context layout and `SET_FIELD` bit positions are HSI-sensitive; incorrect field selection can produce invalid hardware work requests.
- `ctx->ystorm_ag_context.byte0` is intentionally preserved across `memset()`, so callers rely on preexisting aggregate state.
- SGL mode selection must match firmware expectations; using Tx slow-SGL constants in Rx paths appears intentional through shared constants but is easy to misuse.
- The helpers assume non-null task context, SQE, and SGL pointers; validation is left to callers.
- Endianness conversion is mandatory for firmware-visible fields and must be preserved in edits.

## Test/Build Signals
- Build signals include successful compilation against QEDF HSI structs and field macros.
- Unit-style validation can inspect initialized contexts for expected little-endian values, preserved aggregate byte, request type, task id, SGL mode, CQ/cid, sizes, and sense/rsp buffer addresses.
- Integration signals are successful FCoE read/write, ELS/midpath, abort, cleanup, and sequence-recovery operations through the QEDF driver.
