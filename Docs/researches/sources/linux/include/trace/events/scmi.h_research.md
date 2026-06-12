# Research: sources/linux/include/trace/events/scmi.h

## Purpose
This header defines tracepoints for SCMI transport and message exchange. It records fast-channel calls, transfer lifecycle, response waits, receive completion, and hex dumps of SCMI messages.

## Important APIs/data structures
Generated APIs include `trace_scmi_fc_call`, `trace_scmi_xfer_begin`, `trace_scmi_xfer_response_wait`, `trace_scmi_xfer_end`, `trace_scmi_rx_done`, and `trace_scmi_msg_dump`. The fields model SCMI protocol ID, message ID, transfer ID, sequence number, polling mode, in-flight count, timeout, status, channel ID, message type, and payload bytes. `TRACE_SCMI_MAX_TAG_LEN` limits the copied tag string to six bytes.

## Control flow
SCMI code emits a begin event when it allocates or starts a transfer, a wait event when it blocks or polls for a response, receive completion when transport data arrives, and an end event once the transfer has a final status. `scmi_msg_dump` copies the caller-provided payload into a dynamic trace array and prints it as hex.

## Dependencies
The header depends on `<linux/tracepoint.h>` and common kernel helpers such as `strscpy()`, `memcpy()`, and `__print_hex_str()` available in trace macro contexts. It assumes callers pass valid payload buffers for `len` bytes and valid tag strings.

## Integration points
These tracepoints integrate with the SCMI core, transport drivers, tracingfs, perf, and BPF. They allow a transfer ID and sequence number to be followed across send, wait, receive, and completion, which is important for firmware communication debugging.

## Risks
Payload dumping can expose firmware command data and can add overhead if large or frequent. Incorrect `len` or buffer lifetime at the call site would make the dynamic copy unsafe. The short tag length can truncate labels, so tag values should be treated as hints rather than stable identifiers.

## Test/build signals
Build signals are successful generation of `scmi:*` events and valid dynamic-array trace metadata. Runtime signals include matching transfer begin/end pairs, response wait timeouts consistent with SCMI behavior, and readable message hex dumps in `/sys/kernel/tracing/events/scmi/*`.
