# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.c

## Purpose
`tracepoint.c` instantiates brcmfmac tracepoints and implements the central error logging helper `__brcmf_err()`.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` causes the events declared in `tracepoint.h` to be defined in this translation unit.
- `__brcmf_err(struct brcmf_bus *bus, const char *func, const char *fmt, ...)` formats variable arguments with `struct va_format`, emits either device-scoped `dev_err()` or global `pr_err()`, and sends the same formatted message to `trace_brcmf_err()`.

## Control Flow
When compiled outside sparse checker mode, this file defines tracepoints, includes bus/debug context, and exposes `__brcmf_err()`. Callers pass an optional `brcmf_bus`; if present, logging is tied to `bus->dev`, otherwise it falls back to `pr_err`. The function opens a varargs list, populates `va_format`, logs, traces, and closes the varargs list.

## Dependencies
It depends on Linux device, module, tracepoint, and varargs formatting support. Internal dependencies are `bus.h`, `tracepoint.h`, and `debug.h`.

## Integration Points
- Used by the `brcmf_err` logging macro family in brcmfmac files.
- Provides the concrete trace event definitions consumed by ftrace/perf tooling when tracing is enabled.
- Bridges normal kernel error logging with tracepoint-based diagnostics.

## Risks
- The same `va_format` is used for both logging and tracing while the `va_list` is active; the current ordering is important.
- The body is hidden under `#ifndef __CHECKER__`, so sparse/checker builds do not instantiate the same code.
- Incorrect tracepoint declarations in `tracepoint.h` would surface here because this file owns `CREATE_TRACE_POINTS`.

## Test/Build Signals
Build success confirms tracepoint declarations can be instantiated. Runtime signals are visible in kernel logs via `dev_err`/`pr_err` and in tracing output through `brcmf_err` events.
