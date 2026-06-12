# Research: sources/linux/drivers/scsi/qedi/qedi_fw_api.c

## Purpose

`qedi_fw_api.c` translates qedi's protocol-level task parameters into firmware task contexts and iSCSI WQEs. It is the low-level builder used by send paths for SCSI read/write I/O, login, NOP-Out, logout, TMF, text, and cleanup tasks.

## Important APIs/Data Structures

- `init_scsi_sgl_context()` copies SGL physical address, total length, SGE count, and cached SGEs into firmware context descriptors.
- `init_sqe()` programs WQE type, task ID, SGE count, continuation length, CDB size, response behavior, and cleanup WQE flags.
- `init_default_iscsi_task()` resets a firmware context while preserving CDU validation and copies the PDU header into the ystorm context.
- `init_ustorm_task_contexts()` programs remaining receive length, expected data transfer length, SGE count, and DIF error behavior.
- `set_rw_exp_data_acked_and_cont_len()` computes initial unsolicited-data accounting for read/write tasks.
- `init_rtdif_task_context()` programs RDIF/TDIF contexts when DIF parameters are supplied.
- Public initializers implement the API declared in `qedi_fw_iscsi.h`.

## Control Flow

Normal read/write initialization enters `init_initiator_rw_iscsi_task()`, chooses write or read from command header bits, and calls `init_rw_iscsi_task()`. That helper calculates task size, initializes the default context, programs SGL and DIF fields based on direction, sets USTORM accounting, then initializes the SQE. Middle-path functions follow a similar pattern: default context, optional Tx/Rx SGL context, USTORM lengths, then SQE programming. `init_cleanup_task()` takes the shortest path and creates a cleanup WQE.

## Dependencies

The file depends on QED iSCSI HSI definitions, `SET_FIELD`/`GET_FIELD` bitfield macros, endian conversion helpers, and the qedi firmware header structures. It does not allocate memory or ring doorbells; callers own those steps.

## Integration Points

- `qedi_fw.c` calls these functions after allocating a task ID and selecting an SQ slot.
- `qedi_fw_iscsi.h` declares the public interface.
- Firmware consumes the contexts and SQEs written here through the QED offload path.
- SGL classification must match the mapper in `qedi_fw.c`, especially the slow SGL threshold and `small_mid_sge` hint.

## Risks

- Bitfield and endian mistakes directly affect firmware-visible state and are difficult to diagnose from the SCSI layer.
- `init_sqe()` returns early if `task_params->sqe` is null, which avoids dereference but can hide caller bugs if the caller still rings a doorbell.
- DIF programming is conditional and complex; incomplete DIF parameter initialization can create silent data-integrity behavior changes.
- The read/write dispatcher returns `-1` for inconsistent direction flags and sizes; callers must propagate that failure and avoid ringing the SQ.

## Test/Build Signals

- Compile and link success validate type compatibility with QED HSI headers.
- Runtime signals include successful iSCSI login, normal reads and writes, NOP/text/logout exchanges, TMF handling, and cleanup completions.
- Stress tests with single-SGE, cached-SGE, fast-SGL, and slow-SGL I/O are the best coverage for WQE SGE-count logic.
