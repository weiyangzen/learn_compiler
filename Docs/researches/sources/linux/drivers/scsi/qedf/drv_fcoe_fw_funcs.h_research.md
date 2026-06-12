# Research: sources/linux/drivers/scsi/qedf/drv_fcoe_fw_funcs.h

## Purpose
`drv_fcoe_fw_funcs.h` declares the QEDF FCoE firmware task-initialization interface. It defines the common task-parameter bundle and prototypes for initializing FCoE read/write, midpath/unsolicited, abort, cleanup, and sequence-recovery tasks.

## Important APIs/Data Structures
- `struct fcoe_task_params` carries output pointers to `struct fcoe_task_context` and `struct fcoe_wqe`, task type, Tx/Rx byte sizes, connection cid, initiator task id, completion queue RSS number, and tape/disk device classification.
- `init_initiator_rw_fcoe_task()` takes FCoE task params, SCSI SGL params, sense buffer physical address, retry id, and a 32-byte FCP command payload.
- `init_initiator_midpath_unsolicited_fcoe_task()` takes FCoE task params, midpath FC header params, Tx/Rx SGL params, and an FC-header placement flag.
- `init_initiator_abort_fcoe_task()`, `init_initiator_cleanup_fcoe_task()`, and `init_initiator_sequence_recovery_fcoe_task()` declare simple control-task setup helpers.

## Control Flow
This header has no executable flow. It establishes the call contract implemented by `drv_fcoe_fw_funcs.c`: callers allocate/populate task parameter structs and pass them to helpers that fill firmware context and SQE structures.

## Dependencies
- Includes `drv_scsi_fw_funcs.h` for `struct scsi_sgl_task_params`.
- Includes `qedf_hsi.h` for FCoE task context, WQE, task type, and midpath parameter definitions.
- Includes `<linux/qed/qed_if.h>` for QED interface types used by the surrounding driver.

## Integration Points
- Used by QEDF I/O and ELS/FIP code that prepares firmware work requests.
- The implementation file exports matching symbols within the QEDF driver object.
- Bridges higher-level QEDF task descriptions to low-level HSI firmware structs.

## Risks
- The API uses raw pointers for output context and SQE storage; callers must provide correctly allocated and DMA-visible memory where required.
- The 32-byte FCP command payload parameter is assumed to match `struct fcoe_fcp_cmd_payload` size in the implementation.
- Changes to this header must stay synchronized with HSI definitions and the implementation signatures.

## Test/Build Signals
- Build signals are successful inclusion by QEDF sources and type compatibility with `drv_fcoe_fw_funcs.c`.
- Runtime/integration signals are successful firmware task creation across read/write, midpath, abort, cleanup, and sequence-recovery paths.
