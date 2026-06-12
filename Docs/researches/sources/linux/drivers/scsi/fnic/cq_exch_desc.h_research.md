# Research: sources/linux/drivers/scsi/fnic/cq_exch_desc.h

## Purpose

`cq_exch_desc.h` defines completion queue descriptors for exchange-oriented fnic/FCoE work: exchange work queue completions, FCP receive completions, and scatter-gather-list completion/error reports. The file maps compact hardware descriptor fields to decoded exchange IDs, queue indexes, byte counts, FC/FCoE flags, template IDs, and SGL error states.

## Important APIs/Data Structures

- `struct cq_exch_wq_desc` describes an exchange work queue completion and carries an `exchange_id`, template field, exchange status, and common `type_color`.
- `enum cq_exch_status_types` defines exchange completion status values: complete, abort, SGL EOF, and template error.
- `cq_exch_wq_desc_dec()` decodes the shared descriptor fields and masks `exch_status`.
- `struct cq_fcp_rq_desc` describes an FCP receive queue completion, including SOP/EOP/port flags, exchange ID, template, bytes written, VLAN, SOF/EOF, CRC/FCoE/FCS flags, and type/color.
- `cq_fcp_rq_desc_dec()` extracts FCP receive fields using the local masks.
- `struct cq_sgl_desc` reports SGL progress and errors, including exchange ID, queue, active burst offset, total data bytes, template, SGL error, and type/color.
- `enum cq_sgl_err_types` enumerates SGL failure reasons such as overflow, local address errors, response errors, zero/max count errors, ordering errors, and host CQ address errors.
- `cq_sgl_desc_dec()` decodes the SGL descriptor and intentionally treats `exchange_id` as the completed index for common descriptor decoding.

## Control Flow

The file only provides inline decode helpers. Each helper starts with `cq_desc_dec()` to recover common queue/color/index fields, then applies masks and shifts to decode the descriptor-specific fields. The SGL helper has a special path where the exchange ID is passed as the completed index target because the descriptor layout differs from the generic CQ shape.

## Dependencies

- Includes `cq_desc.h` for common completion descriptor decoding.
- Uses kernel integer types and the fnic hardware descriptor ABI.
- Its decoded exchange IDs and SGL errors integrate with fnic I/O completion and error-recovery paths outside this file.

## Integration Points

The exchange descriptor helpers are consumed by completion handlers that need to map firmware/hardware completions back to FCP exchanges and active SCSI I/O. The status and SGL error enums are part of the contract between the vNIC/FCP firmware and the host driver. VLAN, SOF/EOF, CRC, and FCS outputs tie receive completions back to FC frame validation.

## Risks

- Unlike `cq_enet_desc.h`, this file does not convert descriptor fields with explicit endian helpers. The structures use plain integer fields, so correctness depends on the descriptor access convention used by callers and the platform assumptions of this driver code.
- The output-parameter decode APIs are easy to misuse because many fields share integer types.
- `cq_sgl_desc_dec()` relies on a documented layout shortcut that assumes exchange ID can stand in for completed index.
- Mask or shift drift would silently corrupt queue indexes, exchange IDs, byte counts, or error classification.

## Test/Build Signals

- Build signals are header compilation through fnic exchange, FCP receive, and SGL completion code.
- Runtime validation should watch for correct exchange completion matching, SGL error accounting, and FC frame receive handling under normal completion, abort, and SGL error cases.
- No local self-tests exist; the meaningful checks are integration tests that exercise firmware completion processing and error recovery.
