# Research: sources/linux/drivers/scsi/qedf/qedf_hsi.h

## Purpose

`qedf_hsi.h` defines the host software interface structures and enums shared between the QEDF driver and QED FCoE firmware. It describes command queue elements, completion queue elements, response fields, unsolicited-buffer descriptors, error/warning codes, and task transmit states.

## Important APIs and Data Structures

- `struct fcoe_cmdqe_control` and `struct fcoe_cmdqe` define firmware command queue element header and payload layout.
- `struct fcoe_fcp_rsp_flags` and `struct fcoe_cqe_rsp_info` describe FCP response completion status, residuals, sense/response lengths, RX_ID, and firmware underrun indicators.
- `struct fcoe_err_report_entry` and `struct fcoe_warning_report_entry` carry error/warning bitmaps, sequence offsets, RX_ID, and optional BD information.
- `struct fcoe_unsolic_info` describes unsolicited receive completions with BD metadata, connection id, and packet length.
- `union fcoe_cqe_info` and `struct fcoe_cqe` define the full completion queue entry layout and bitfields for task id and CQE type.
- `enum fcoe_cqe_type` identifies good, unsolicited, error, warning, cleanup, ABTS, dummy, and local completion CQEs.
- `enum fcoe_fp_error_warning_code`, `enum fcoe_sp_error_code`, and `enum fcoe_task_tx_state` enumerate firmware-reported conditions and task transmit states.

## Control Flow

This header has no executable control flow. Its bit masks and enum values drive control flow in `qedf_io.c` and `qedf_els.c`: CQE type dispatch selects completion handlers, response flags determine SCSI result parsing, warning/error codes decide REC/SRR versus ABTS recovery, and unsolicited info points back to BDQ buffers.

## Dependencies

The header includes QED common HSI, storage common, and FCoE common headers. All multi-byte firmware-visible fields use little-endian types where appropriate, with explicit bit mask/shift macros for packed fields.

## Integration Points

- `qedf_io.c` consumes `struct fcoe_cqe`, `fcoe_cqe_rsp_info`, error/warning entries, ABTS info, unsolicited info, and response flag masks.
- `qedf_els.c` uses middle-path completion info for response lengths.
- `qedf.h` requires this file before other QED includes and exposes `struct fcoe_cqe` in public driver prototypes.
- Firmware helper functions populate tasks and queue entries according to these layouts.

## Risks

- This file is layout-sensitive. Any packing, endian, enum, or bitfield mismatch with firmware can corrupt queue interpretation.
- Some comments contain typos, but the semantic risk is in the numeric values and structure sizes, not comments.
- Error/warning enums are used as bit positions; inserting or reordering values without firmware coordination would change behavior.

## Test/Build Signals

- Compile-time structure compatibility with QED headers is the baseline signal.
- Runtime signals include correct CQE type decoding, accurate SCSI residual/sense parsing, valid unsolicited BDQ indices, and expected warning/error recovery decisions.
- Firmware interoperability tests should exercise good completions, underruns, ABTS, cleanup, REC_TOV warning, and unsolicited frame paths.
