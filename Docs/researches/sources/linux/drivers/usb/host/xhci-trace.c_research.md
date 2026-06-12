# Research: sources/linux/drivers/usb/host/xhci-trace.c

## Purpose
This file instantiates the xHCI tracepoint definitions declared in `xhci-trace.h`. It is intentionally small: by defining `CREATE_TRACE_POINTS` before including the trace header, it causes the Linux tracepoint machinery to emit the storage and registration code for the xHCI trace events.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` is the tracepoint-generation switch consumed by `<trace/define_trace.h>` through `xhci-trace.h`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(xhci_dbg_quirks)` and `EXPORT_TRACEPOINT_SYMBOL_GPL(xhci_dbg_init)` make two tracepoints available to GPL modules.
- All substantive event classes, trace event layouts, and print formats are declared in `xhci-trace.h`; this C file is the single compilation unit that materializes them.

## Control Flow
At compile time, this file defines `CREATE_TRACE_POINTS`, includes `xhci-trace.h`, and lets the trace header include `<trace/define_trace.h>` after its declarations. At module or built-in initialization time, the generated tracepoint sections are available to ftrace/perf infrastructure as part of the xHCI host driver object. No runtime functions are manually defined here beyond exporting selected tracepoint symbols.

## Dependencies
- Depends directly on `xhci-trace.h`.
- Depends indirectly on Linux tracepoint infrastructure and the xHCI types included by the trace header.
- Build integration depends on the host Makefile compiling this object with `-I$(src)` so `define_trace.h` can re-include `xhci-trace.h` through the configured trace include path.

## Integration Points
- Integrated into the xHCI host build as the tracepoint provider object.
- Other xHCI files call generated `trace_xhci_*()` helpers declared from `xhci-trace.h`; this file supplies the corresponding tracepoint definitions.
- GPL modules can reference the exported `xhci_dbg_quirks` and `xhci_dbg_init` tracepoints.

## Risks
- There must be exactly one C file defining `CREATE_TRACE_POINTS` for this trace header. Duplicating it elsewhere would create duplicate tracepoint definitions.
- Removing this file or failing to compile it would leave tracepoint users with declarations but no definitions.
- The export list is narrow; external modules needing other tracepoints would require explicit additional exports.

## Test/Build Signals
- Build should succeed without duplicate or missing `__tracepoint_xhci_*` symbols.
- Runtime tracefs/perf/ftrace should list xHCI events under the `xhci-hcd` trace system when the driver is built.
- Module link checks should confirm `xhci_dbg_quirks` and `xhci_dbg_init` are exported as GPL tracepoint symbols.
