# Research: sources/linux/drivers/soc/qcom/trace-aoss.h

## Purpose
Defines tracepoints for Qualcomm AOSS message transmission, capturing outgoing messages and completion status for debugging AOSS communication.

## Important APIs/Data Structures
- `TRACE_SYSTEM qcom_aoss` names the trace subsystem.
- `TRACE_EVENT(aoss_send)` records the message string.
- `TRACE_EVENT(aoss_send_done)` records the message string plus integer return code.
- `TRACE_INCLUDE_FILE trace-aoss` and `TRACE_INCLUDE_PATH .` support trace generation from the local directory.

## Control Flow
This header contains no runtime control flow. It expands into tracepoint declarations when included by AOSS code and into definitions when consumed through `trace/define_trace.h`. Callers emit events around send and send-completion paths.

## Dependencies
Depends on Linux tracepoint infrastructure and correct single-definition inclusion rules using `TRACE_HEADER_MULTI_READ`.

## Integration Points
Used by the Qualcomm AOSS driver to expose events under tracing facilities such as ftrace/perf. Event fields are formatted as message text and completion return code.

## Risks
The tracepoint stores strings with `__string`, so callers must pass valid C strings. Header path/file macros must match the file name or trace generation will fail. Message contents may include firmware command payloads, so tracing can expose operational data.

## Test/Build Signals
Successful build generates `qcom_aoss:aoss_send` and `qcom_aoss:aoss_send_done` trace events. Runtime validation is enabling these events and observing message/return-code records during AOSS transactions.
