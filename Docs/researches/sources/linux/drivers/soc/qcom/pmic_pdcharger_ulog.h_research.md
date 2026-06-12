# Research: sources/linux/drivers/soc/qcom/pmic_pdcharger_ulog.h

## Purpose
This header defines the tracepoint used by the PMIC ChargerPD ulog debug driver. It is structured as a standard Linux trace event header with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and inclusion of `<trace/define_trace.h>`.

## Important APIs/data structures
The key API is `TRACE_EVENT(pmic_pdcharger_ulog_msg, ...)`, which accepts a `char *msg`, stores it as a dynamic trace string, and prints it as `%s`. `TRACE_SYSTEM` is set to `pmic_pdcharger_ulog`.

## Control flow
There is no normal runtime control flow in the header. During compilation, one C file defines `CREATE_TRACE_POINTS` before including this header, causing the tracepoint definitions to be emitted. At runtime, `pmic_pdcharger_ulog.c` calls `trace_pmic_pdcharger_ulog_msg(token)` for each parsed log line.

## Dependencies
The header depends on `<linux/tracepoint.h>` and Linux trace event generation. The include guard allows `TRACE_HEADER_MULTI_READ` as required by tracepoint headers.

## Integration points
`pmic_pdcharger_ulog.c` is the producer of this trace event. Userspace tracing tools can enable the `pmic_pdcharger_ulog_msg` event under the `pmic_pdcharger_ulog` trace system to capture ChargerPD log lines.

## Risks
The tracepoint copies strings using the trace event string helpers, so callers must pass a valid NUL-terminated message at call time. The include path is `.` and include file is `pmic_pdcharger_ulog`, so build-system placement must allow trace generation to resolve the local header correctly.

## Test/build signals
Build success validates tracepoint generation. Runtime validation is the presence of the `pmic_pdcharger_ulog` trace system and log lines appearing when the RPMSG ulog driver emits `trace_pmic_pdcharger_ulog_msg()`.
