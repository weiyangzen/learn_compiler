# Research: sources/linux/drivers/net/wireless/ath/wil6210/trace.c

## Purpose

`trace.c` instantiates wil6210 tracepoints by defining `CREATE_TRACE_POINTS` and including `trace.h`. It is the required compilation unit that emits tracepoint definitions for the declarations in the trace header.

## Important APIs and Data Structures

- `CREATE_TRACE_POINTS` selects tracepoint definition mode.
- Including `trace.h` expands `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations into actual tracepoint objects when tracing is enabled.
- The file includes `linux/module.h` so tracepoint symbols integrate with module builds.

## Control Flow

There is no runtime control flow in this file. Tracepoint call sites elsewhere invoke the generated trace functions when tracing is compiled in and enabled.

## Dependencies

The file depends on Linux tracepoint infrastructure and on `trace.h`, which in turn depends on wil6210 core and TX/RX descriptor helpers.

## Integration Points

`interrupt.c` calls IRQ tracepoints. TX/RX and WMI paths can call tracepoints declared in `trace.h`. Kernel ftrace/perf tooling consumes the generated trace events under the `wil6210` trace system.

## Risks

There must be exactly one translation unit defining `CREATE_TRACE_POINTS` for these trace events. If trace declarations in `trace.h` reference unavailable helper functions or fields, this instantiation file will fail compilation.

## Test and Build Signals

Build signals are successful tracepoint generation and module linking. Runtime signals include `wil6210:*` events appearing under tracing events and IRQ/WMI/TX/RX trace calls producing records when enabled.
