# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.h

## Purpose

This header declares trace events for RVU/OTX2 mailbox and NIX parse observability. It lets driver paths emit structured trace data for message allocation, send, response checking, interrupts, processing errors, timeouts, mailbox status, and parse-word dumps.

## Important APIs/Data Structures

- `TRACE_SYSTEM rvu` groups all events under the `rvu` tracing subsystem.
- Events include `otx2_msg_alloc`, `otx2_msg_send`, `otx2_msg_check`, `otx2_msg_interrupt`, `otx2_msg_process`, `otx2_msg_wait_rsp`, `otx2_msg_status`, and `otx2_parse_dump`.
- Each `TRACE_EVENT` defines a prototype, arguments, trace entry fields, fast assignment block, and printable format.
- The trace events use `pci_name(pdev)` and `otx2_mbox_id2name()` to make raw device and message IDs readable.
- `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` enable standard Linux tracepoint generation.

## Control Flow

The header itself does not execute control flow, but the generated `trace_otx2_*` helpers are called from mailbox and parse paths. When tracing is disabled, calls are low overhead; when enabled, each call records the fields declared in `TP_STRUCT__entry` and formats them through `TP_printk`.

## Dependencies

- Includes Linux tracepoint, PCI, and type headers.
- Includes `mbox.h` for mailbox IDs and `otx2_mbox_id2name()`.
- Requires one C translation unit, `rvu_trace.c`, to define `CREATE_TRACE_POINTS` before inclusion.

## Integration Points

- AF and NIC mailbox paths use these events to debug down/up mailbox traffic and interrupt dispatch.
- NIX parse dump tracing records six 64-bit parse words for packet classification debugging.
- tracefs, ftrace, perf, and kernel tracing tools consume the generated event formats.

## Risks

- Trace events dereference message IDs through `otx2_mbox_id2name()`, so unknown IDs must be handled safely by that helper.
- The parse dump event copies six words from a pointer; callers must pass a valid buffer of at least six `u64` values.
- Trace field names and formatting are user-visible ABI for debugging scripts, so changes can break observability tooling.
- Excessive tracing of hot mailbox paths can perturb timing when enabled.

## Test/Build Signals

- Build signal: generated trace helpers compile and are instantiated by `rvu_trace.c`.
- Runtime signal: enabling `rvu:otx2_msg_interrupt` or related events shows mailbox traffic with readable device and message names.
- Failure signal: no tracefs events, malformed message names, or crashes when parse dump tracing is enabled indicate trace integration issues.
