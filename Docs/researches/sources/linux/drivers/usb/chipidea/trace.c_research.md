# Research: sources/linux/drivers/usb/chipidea/trace.c

## Purpose
`trace.c` instantiates ChipIdea gadget tracepoints and provides the `ci_log` helper that emits formatted messages through the trace subsystem.

## Important APIs/Data Structures
The file defines `CREATE_TRACE_POINTS` before including `trace.h`, causing the `ci_log`, `ci_prepare_td`, and `ci_complete_td` tracepoints declared there to be generated. It implements `ci_log(struct ci_hdrc *ci, const char *fmt, ...)`, wrapping variadic arguments in `struct va_format`.

## Control Flow
Callers invoke `ci_log` with a controller and printf-style message. The function starts a varargs list, fills `va_format`, calls `trace_ci_log`, and ends the varargs list. Tracepoint enablement and buffering are handled by the kernel tracing framework.

## Dependencies
It depends on `trace.h`, Linux tracepoint generation, `struct ci_hdrc`, and standard varargs handling. The Makefile supplies `-I$(src)` so `define_trace.h` can find `trace.h`.

## Integration Points
This object is compiled when `CONFIG_USB_CHIPIDEA_UDC` is enabled. Gadget/UDC code can call `ci_log` and the generated tracepoint wrappers for transfer descriptor preparation/completion.

## Risks
Trace generation requires exactly one translation unit defining `CREATE_TRACE_POINTS`; duplicating it elsewhere would cause duplicate symbols. `ci_log` relies on tracepoint code consuming the `va_format` before `va_end`, which is the standard tracepoint pattern.

## Test/Build Signals
Build signals include no duplicate or missing trace symbols. Runtime signals include `chipidea:ci_log`, `chipidea:ci_prepare_td`, and `chipidea:ci_complete_td` appearing in tracing when gadget support is built.
