# Research: sources/linux/drivers/scsi/qedi/qedi_fw_iscsi.h

## Purpose

`qedi_fw_iscsi.h` declares the interface for building firmware iSCSI task contexts and submission queue entries. It is the contract between high-level qedi iSCSI command code and the lower-level context initializer in `qedi_fw_api.c`.

## Important APIs/Data Structures

- `struct iscsi_task_params` bundles the firmware task context, SQE pointer, transmit and receive sizes, connection ICID, initiator task ID, and CQ RSS number.
- `struct iscsi_conn_params` carries iSCSI connection limits and booleans for initial R2T and immediate data.
- `init_initiator_rw_iscsi_task()` initializes SCSI read/write tasks.
- `init_initiator_login_request_task()`, `init_initiator_logout_request_task()`, `init_initiator_text_request_task()`, and `init_initiator_nop_out_task()` initialize middle-path iSCSI PDUs.
- `init_initiator_tmf_request_task()` initializes task management requests.
- `init_cleanup_task()` creates a firmware cleanup SQE.

## Control Flow

The header declares call flow rather than executing it. `qedi_fw.c` fills the parameter structs, points `sqe` at a send-queue slot, and calls one of these initializers before ringing the endpoint doorbell.

## Dependencies

The header includes `qedi_fw_scsi.h`, which supplies SGL and SCSI command parameter structures. It relies on iSCSI protocol and firmware HSI types made available by the included headers.

## Integration Points

- `qedi_fw.c` is the main caller for all declared functions.
- `qedi_fw_api.c` implements every declaration.
- Firmware-visible structures such as `struct iscsi_task_context`, `struct iscsi_wqe`, and protocol PDU header structs come from the QED iSCSI HSI headers included through qedi support headers.

## Risks

- The API assumes the caller has already allocated and zeroed valid firmware task context memory and selected a valid SQE slot.
- The same `iscsi_task_params` struct is reused for normal I/O, middle-path commands, and cleanup, so incorrect size or ICID fields can misprogram firmware.
- Callers must provide matching Tx/Rx SGL parameter pointers for the requested transfer direction.

## Test/Build Signals

- Link success validates that `qedi_fw_api.c` exports matching function definitions.
- Runtime send paths validate the contract through successful login, text, NOP, logout, TMF, cleanup, and SCSI I/O completions.
