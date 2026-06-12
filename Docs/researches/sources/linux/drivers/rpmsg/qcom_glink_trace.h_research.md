# Research: sources/linux/drivers/rpmsg/qcom_glink_trace.h

## Purpose
This header defines tracepoints for Qualcomm GLINK native protocol commands. It gives developers dynamic tracing visibility into version negotiation, channel lifecycle, intents, data transfer, read notifications, and signal changes.

## Important APIs and data structures
The file uses `TRACE_EVENT()` declarations from the Linux tracepoint framework. Events include `qcom_glink_cmd_version`, `qcom_glink_cmd_version_ack`, `qcom_glink_cmd_open`, `qcom_glink_cmd_close`, `qcom_glink_cmd_open_ack`, `qcom_glink_cmd_intent`, `qcom_glink_cmd_rx_done`, `qcom_glink_cmd_rx_intent_req`, `qcom_glink_cmd_rx_intent_req_ack`, `qcom_glink_cmd_tx_data`, `qcom_glink_cmd_close_ack`, `qcom_glink_cmd_read_notif`, and `qcom_glink_cmd_signal`. Each event has convenience `_tx` and `_rx` wrapper macros that append a direction boolean.

## Control flow
There is no runtime control flow in the usual driver sense. Including code emits tracepoint definitions when `CREATE_TRACE_POINTS` is set in the implementation file. GLINK native code calls the generated trace functions at protocol send/receive points, and the trace subsystem records formatted fields for enabled events.

## Dependencies
The header depends on `<linux/tracepoint.h>` and `qcom_glink_native.h`. It sets `TRACE_SYSTEM` to `qcom_glink`, `TRACE_INCLUDE_FILE` to `qcom_glink_trace`, and includes `<trace/define_trace.h>` after the guard, following kernel tracepoint conventions.

## Integration points
The integration surface is the generated `trace_qcom_glink_*` functions used by the GLINK native implementation. Users consume these through ftrace, tracefs, perf, or dynamic tracing tools under the `qcom_glink` trace system.

## Risks
Trace event field types cast some `size_t` values into `u32` fields, so very large sizes would be truncated in trace output. String fields rely on valid remote and channel pointers at trace call time. Tracepoint header include ordering must remain compatible with kernel trace generation rules.

## Test and build signals
Build failures usually show up as trace macro or duplicate definition errors. Runtime validation is enabling `qcom_glink:*` events in tracefs and observing expected tx/rx entries during GLINK channel setup and data transfer.
