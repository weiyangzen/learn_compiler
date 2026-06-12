# Research: sources/linux/drivers/soc/qcom/pmic_pdcharger_ulog.c

## Purpose
This file is a manually loaded debug RPMSG driver that periodically requests PMIC ChargerPD ulog text and emits each log line through a tracepoint.

## Important APIs/data structures
The driver registers an RPMSG driver for `PMIC_LOGS_ADSP_APPS`. It defines `pmic_pdcharger_ulog_hdr`, `pmic_pdcharger_ulog`, `get_ulog_req_msg`, and `get_ulog_resp_msg`. It creates tracepoints by defining `CREATE_TRACE_POINTS` before including `pmic_pdcharger_ulog.h`.

## Control flow
Probe allocates state, stores the RPMSG device, initializes delayed work, saves driver data, and sends an immediate `GET_CHG_ULOG_REQ`. The callback checks the opcode; for `GET_CHG_ULOG_REQ`, it schedules the next request after `LOG_DEFAULT_TIME_MS` and parses the response buffer. Parsing requires the full response size, forces NUL termination at the last byte, splits on newline, and emits non-empty lines through `trace_pmic_pdcharger_ulog_msg()`. Remove cancels delayed work.

## Dependencies
The file depends on RPMSG, module infrastructure, slab allocation, delayed work, and the local tracepoint header. It includes PDR and debugfs headers, though the visible code does not use PDR or debugfs directly.

## Integration points
The remote ADSP-side service must expose the `PMIC_LOGS_ADSP_APPS` RPMSG channel and understand owner `32778`, request/response type `1`, and opcode `0x18`. Users consume output through the Linux tracing subsystem event defined in `pmic_pdcharger_ulog.h`.

## Risks
The callback reads the header before checking that `len` is at least the header size, so malformed short RPMSG frames could cause invalid access. The handler requires an exact full `get_ulog_resp_msg` size, so variable-length or truncated log packets are rejected. Requests are periodic only after successful recognized responses; an initial send failure is ignored by probe. The module intentionally omits `MODULE_DEVICE_TABLE`, so automatic module loading is not expected.

## Test/build signals
Build coverage should include RPMSG and tracepoint generation for the local header. Runtime signals include manual module load, RPMSG probe on `PMIC_LOGS_ADSP_APPS`, periodic GET requests, visible `pmic_pdcharger_ulog:pmic_pdcharger_ulog_msg` trace events, and delayed work cancellation on remove.
