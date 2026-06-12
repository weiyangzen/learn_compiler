# Research: sources/linux/drivers/scsi/snic/snic_fwint.h

## Purpose
This header defines the host-to-firmware and firmware-to-host protocol for the `snic` driver. It specifies request/response opcodes, status codes, fixed request and completion layouts, SCSI command payloads, task-management payloads, reset messages, async event notifications, and color-bit helpers.

## Important APIs/Data Structures
Important types include `enum snic_io_type`, `enum snic_io_status`, `struct snic_io_hdr`, `struct snic_host_req`, and `struct snic_fw_req`. Firmware payloads include `snic_exch_ver_req/rsp`, `snic_report_tgts`, `snic_icmnd`, `snic_icmnd_cmpl`, `snic_itmf`, `snic_itmf_cmpl`, `snic_hba_reset`, `snic_notify_msg`, and `snic_async_evnotify`. `snic_io_hdr_enc()` and `snic_io_hdr_dec()` encode/decode common headers; `snic_color_enc()` and `snic_color_dec()` manage CQ color bits.

## Control Flow
Request paths fill `struct snic_host_req` with `snic_io_hdr_enc()` and a union payload, queue the 128-byte request to firmware, and later completion paths decode a 64-byte `struct snic_fw_req`. Firmware CQ service uses `snic_color_dec()` to determine whether a completion is new before dispatching by `hdr.type`.

## Dependencies
The header relies on Linux endian conversion and memory barriers. It is consumed by resource helpers, request initializers, discovery, SCSI command handling, and firmware completion service.

## Integration Points
`snic_res.h` initializes I/O and task-management requests with these layouts. `snic_scsi.c` dispatches `SNIC_RSP_*` completions and maps firmware status to SCSI results. `vnic_cq_fw.h` consumes `struct snic_fw_req` descriptors directly from the firmware completion queue.

## Risks
The ABI is fixed-size and hardware-facing: `SNIC_HOST_REQ_LEN` is 128 bytes and `SNIC_FW_REQ_LEN` is 64 bytes. The `VERIFY_REQ_SZ` and `VERIFY_CMPL_SZ` macros are empty, so this file currently lacks compile-time size validation for individual payloads. The header stores `init_ctx` as `ulong`, binding protocol assumptions to host pointer width.

## Test/Build Signals
Compile with `snic` verifies basic struct visibility but not all ABI sizes. Runtime validation comes from successful version exchange, report targets, SCSI I/O, task management, reset completions, and correct CQ color-bit wrap behavior.
