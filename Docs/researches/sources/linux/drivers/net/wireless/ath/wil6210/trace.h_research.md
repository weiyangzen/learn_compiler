# Research: sources/linux/drivers/net/wireless/ath/wil6210/trace.h

## Purpose

`trace.h` declares wil6210 trace events for WMI messages, driver logs, IRQ causes, RX descriptors/statuses, TX descriptors, TX completions, and TX status messages. It provides structured observability for the driver's hot paths.

## Important APIs and Data Structures

- `TRACE_SYSTEM wil6210` groups events under the wil6210 trace subsystem.
- WMI event class `wil6210_wmi` backs `wil6210_wmi_cmd` and `wil6210_wmi_event`.
- Log event class `wil6210_log_event` backs error, info, and debug log tracepoints.
- IRQ events include `wil6210_irq_pseudo`, `wil6210_irq_rx`, `wil6210_irq_tx`, `wil6210_irq_misc`, and `wil6210_irq_misc_thread`.
- RX/TX events include `wil6210_rx`, `wil6210_rx_status`, `wil6210_tx`, `wil6210_tx_done`, and `wil6210_tx_status`.
- The `NOTRACE` fallback defines trace functions as inline no-ops.

## Control Flow

Trace event macros define field extraction at call sites. RX and TX events pull fields from descriptor/status helpers, WMI events copy message bytes up to bounded lengths, and IRQ events format bit flags. When tracing is disabled via `NOTRACE`, calls compile to no-op inline functions. At the end, `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` route generation through `<trace/define_trace.h>`.

## Dependencies

The header depends on Linux tracepoint macros, wil6210 core structures, TX/RX descriptor helpers, WMI command structures, and IRQ bit definitions. It must be included consistently so `trace.c` can instantiate events and other files can call them.

## Integration Points

`interrupt.c` emits IRQ tracepoints. WMI and TX/RX paths use the declared events for command/event and packet-level diagnostics. The kernel tracing subsystem exposes the events to ftrace/perf users.

## Risks

Trace field extraction runs in hot paths, so helpers must be safe for the provided descriptors and status messages. Event payload sizes must remain bounded to avoid excessive trace overhead. The no-op fallback must keep prototypes compatible with real trace functions or non-tracing builds can diverge from tracing builds.

## Test and Build Signals

Build signals include successful compilation both with tracepoints enabled and with `NOTRACE` behavior. Runtime signals include enabling `wil6210` trace events, observing formatted IRQ/WMI/TX/RX records, and no crashes when tracing malformed or short packet/status data.
