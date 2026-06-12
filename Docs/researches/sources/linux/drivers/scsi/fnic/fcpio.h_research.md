# Research: sources/linux/drivers/scsi/fnic/fcpio.h

## Purpose

`fcpio.h` defines the host-to-firmware and firmware-to-host command formats for the fnic FCP I/O interface. It is a wire-format header: command types, status codes, tag encoding, fixed-size request/response envelopes, initiator and target mode payloads, reset/FLOGI/lunmap messages, color-bit handling, and LUN map table structures.

## Important APIs/Data Structures

- `enum fcpio_type` enumerates all firmware protocol message types, including initiator commands/completions, initiator task management, target commands/data/responses/task management, ACK/reset/FLOGI registration/echo/lunmap/FIP FLOGI registration messages.
- `enum fcpio_status` defines firmware status and completion error codes, from `FCPIO_SUCCESS` through invalid request, resource, abort, timeout, SGL/MSS errors, target task-management failures, path failures, and lunmap changes.
- `struct fcpio_tag` carries either a request ID or `{rx_id, ox_id}` exchange IDs. Inline helpers encode/decode both forms.
- `struct fcpio_header` prefixes all protocol messages with type, status, reserved bytes, and tag.
- Initiator request structures include `fcpio_icmnd_16`, `fcpio_icmnd_32`, and `fcpio_itmf`.
- Target request/response structures include `fcpio_tdata`, `fcpio_txrdy`, `fcpio_trsp`, `fcpio_ttmf_ack`, `fcpio_tabort`, `fcpio_tcmnd_16`, `fcpio_tcmnd_32`, `fcpio_tdrsp_cmpl`, `fcpio_ttmf`, and `fcpio_tabort_cmpl`.
- Misc structures include `fcpio_reset`, `fcpio_flogi_reg`, `fcpio_flogi_fip_reg`, `fcpio_echo`, and lunmap request/completion/change records.
- `struct fcpio_host_req` is the 128-byte host request envelope.
- `struct fcpio_fw_req` is the 64-byte firmware request/completion envelope.
- `fcpio_color_enc()` and `fcpio_color_dec()` manipulate the completion color bit in the last byte of a firmware request; decode uses `rmb()` to order descriptor reads.
- `struct fcpio_lunmap_entry` and `struct fcpio_lunmap_tbl` define SCSI vNIC LUN mapping.

## Control Flow

There is no active control flow in this header. The inline helpers provide small encode/decode operations for tags, headers, and color bits. Host code builds a `fcpio_host_req` by filling the header and one union member; firmware completion code reads a `fcpio_fw_req`, checks the color bit first, then decodes the header and union payload according to `hdr.type`.

## Dependencies

- Includes `<linux/if_ether.h>` for Ethernet address sizing used by FLOGI registration payloads.
- Uses kernel fixed-width types, endian expectations, and memory barrier `rmb()`.
- Integrates with `fnic.h` APIs such as `fnic_flogi_reg_handler()`, `fnic_fcpio_reset()`, command queueing, abort, reset, and completion handlers through protocol structures.

## Integration Points

This header is the ABI between the fnic host driver and FCP firmware. SCSI queueing code uses the initiator command structures for CDBs, SGLs, sense buffers, LUNs, D_IDs, and timeout values. Discovery code uses FLOGI registration formats after FC/FIP login. Completion handlers use firmware response structures to finish SCSI commands, task management, resets, and ACK processing.

## Risks

- Layout is protocol-critical. Changing field order, size, padding, or envelope length would break firmware compatibility.
- Several multi-byte fields are plain integer types rather than explicitly annotated endian types; callers must know whether payload fields are CPU-endian or firmware-endian.
- Color-bit decode requires the read memory barrier; removing or moving it can expose stale completion data.
- The union envelopes rely on `FCPIO_HOST_REQ_LEN` and `FCPIO_FW_REQ_LEN`; adding payload fields without validating total size can overflow the firmware ABI.
- Tags have two interpretations, so using request IDs where exchange IDs are expected can misroute completions.

## Test/Build Signals

- Compile-time signals should include structure size checks in consuming code if available; this header itself does not define `static_assert`s.
- Runtime signals include successful SCSI command completion, abort/reset handling, FLOGI/FIP registration completion, ACK advancement, and lunmap update handling.
- Error-path validation should exercise `FCPIO_TIMEOUT`, `FCPIO_ABORTED`, SGL errors, task management failures, and firmware reset completion.
