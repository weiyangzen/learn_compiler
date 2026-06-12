# Research: sources/linux/drivers/thunderbolt/trace.h

## Purpose

`trace.h` defines Thunderbolt tracepoints for raw configuration traffic. It formats transmit, receive, and event packets with packet type, domain index, dropped status for RX, decoded route/fields for known message classes, and the raw 32-bit data words.

## Important APIs/Data Structures

- Trace system declaration: `TRACE_SYSTEM thunderbolt`.
- Type formatting: `tb_cfg_type_name()` and `show_type_name()` map Thunderbolt config package constants to symbolic trace output.
- Formatting helpers: `show_data_read_write()`, `show_data_error()`, `show_data_event()`, `show_route()`, and `show_data()` decode common fields from raw packet words.
- Trace event class: `DECLARE_EVENT_CLASS(tb_raw, ...)` captures `index`, `type`, `size`, and a dynamic `u32` data array.
- Trace events: `tb_tx` and `tb_event` reuse `tb_raw`; `tb_rx` adds a `dropped` boolean.
- The file ends with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` as required by Linux tracepoint generation.

## Control Flow

When a Thunderbolt packet is traced, the event stores the domain index, package type, word count, and a copy of the raw packet bytes into the dynamic trace buffer. Printing uses `show_type_name()` for the package type and `show_data()` for context-sensitive details.

`show_data()` switches on the package type. Read/write packets print route and request address fields; error packets print route and error details; event packets print route, port, and unplug state; ICM packets force `route=0` because they target the host router; all other types still print the route when possible. It then appends every captured 32-bit word as a hex array and null-terminates the trace sequence.

`tb_rx` follows the same formatting as the raw class but includes `dropped=%u` in its output, allowing receive-path diagnostics to distinguish packets processed from packets discarded by higher layers.

## Dependencies

- Includes `<linux/trace_seq.h>` and `<linux/tracepoint.h>`.
- Includes local `tb_msgs.h` for package structures and constants: `struct cfg_read_pkg`, `struct cfg_error_pkg`, `struct cfg_event_pkg`, `struct tb_cfg_header`, `TB_CFG_PKG_*`, and `tb_cfg_get_route()`.
- Depends on the kernel tracepoint macro system, including `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, `TRACE_EVENT`, `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk`.

## Integration Points

- Thunderbolt control-path code can emit `trace_tb_tx`, `trace_tb_rx`, and `trace_tb_event` calls generated from these definitions.
- The decoded route and config address fields make this trace output useful when correlating packet-level behavior with tunnel/path setup in `tunnel.c`.
- `tb_rx` dropped status gives receive queue diagnostics for controller or mailbox handling without changing normal driver logging.
- Symbolic package names are bound to `tb_msgs.h`; adding package types there should be reflected in `show_type_name()` if readable traces are desired.

## Risks

- The dynamic data array length is `size / 4`, while `memcpy()` copies `size` bytes. Callers must pass sizes that are valid for the underlying packet data and compatible with the trace structure.
- Formatting helpers cast raw `u32 *` data to specific packet structures based only on the package type. Malformed, truncated, or mismatched packets can produce misleading decoded fields.
- ICM messages are displayed with `route=0` by convention, so traces do not expose an actual route field for those packet classes.
- Package constants not listed in `show_type_name()` appear less readably in trace output.

## Test/Build Signals

- Build success depends on tracepoint generation accepting this header and on all package constants/structures matching `tb_msgs.h`.
- Runtime validation is available by enabling the Thunderbolt tracepoints and checking that TX, RX, event, dropped status, package type, route, decoded fields, and raw data arrays appear as expected.
- There are no local unit tests in this header; regressions normally surface as compile errors in trace generation or incorrect ftrace/perf output.
