# Research: sources/linux/drivers/char/tpm/tpm-buf.c
## Purpose
This file implements the TPM command/response buffer utility layer. It provides page-backed `tpm_buf` allocation, marshaling helpers for big-endian TPM wire fields, bounds tracking, and structured reads back out of response buffers.

## Important APIs/Data Structures
- `tpm_buf_init()` and `tpm_buf_reset()` initialize command buffers with a TPM header.
- `tpm_buf_init_sized()` and `tpm_buf_reset_sized()` initialize TPM2B-style length-prefixed buffers.
- `tpm_buf_append*()` helpers append raw bytes and endian-converted scalars.
- `tpm_buf_append_handle()` tracks handle count for later TPM2 session processing.
- `tpm_buf_read_u8()`, `_u16()`, and `_u32()` implement bounded response parsing.

## Control Flow
Callers allocate a page-sized buffer with `tpm_buf_init()` or `tpm_buf_init_sized()`, append fields in wire order, send the buffer through TPM command helpers, then optionally parse the response with the read helpers. Append operations automatically update either the TPM header length or the TPM2B embedded size. Overflow and boundary violations do not crash immediately; they set internal flags so subsequent operations can detect that the logical buffer became invalid.

## Dependencies
- TPM command definitions from `<linux/tpm_command.h>` and core TPM types from `<linux/tpm.h>`.
- Used heavily by TPM1, TPM2, and session-management files in this subset.

## Integration Points
- The common marshaling layer for `tpm1-cmd.c`, `tpm2-cmd.c`, `tpm2-sessions.c`, `tpm2-space.c`, and selected sysfs helpers.
- The `handles` counter is specifically consumed by TPM2 session code when locating parameter and authorization areas.

## Risks
- Buffer size is fixed at one page, so large or malformed command builders can overflow; the code records this via `TPM_BUF_OVERFLOW` but depends on callers noticing downstream failures.
- `tpm_buf_append_handle()` rejects TPM2B buffers only with a device error log, not a hard failure, so misuse can continue until later parsing or command execution fails.
- The response read helpers mark boundary errors but return zeroed values, which can hide the original parsing mistake if the caller does not inspect higher-level validation.

## Test/Build Signals
- Built unconditionally into the core TPM object.
- The `WARN()` and `WARN_ON()` sites are the main diagnostics for marshaling misuse.
- Successful build and link of nearly every protocol file in this subset indirectly validates the exported buffer helper API.
