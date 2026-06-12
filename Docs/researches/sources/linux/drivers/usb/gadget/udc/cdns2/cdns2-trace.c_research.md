# Research: sources/linux/drivers/usb/gadget/udc/cdns2/cdns2-trace.c

## Purpose
`cdns2-trace.c` is the tracepoint instantiation unit for the CDNS2 USBHS-DEV gadget driver. It defines `CREATE_TRACE_POINTS` and includes `cdns2-trace.h` so the trace event declarations in the header produce storage and registration code in exactly one compilation unit.

## Important APIs and Data Structures
The file has no local functions or data structures. Its significant API is the tracepoint generation pattern used by Linux trace events: `#define CREATE_TRACE_POINTS` followed by the trace header include. The resulting tracepoints are the events declared in `cdns2-trace.h`, including endpoint, request, TRB, IRQ, EP0, ring, and pullup events.

## Control Flow
There is no runtime control flow authored in this file. At build time, the trace event macros expand into tracepoint definitions. At runtime, CDNS2 implementation code can call generated helpers such as `trace_cdns2_request_enqueue()` or `trace_cdns2_usb_irq()`; those helpers exist because this file instantiates the trace system.

## Dependencies
This file depends entirely on `cdns2-trace.h` and the Linux tracepoint infrastructure included from that header. It indirectly depends on `cdns2-gadget.h`, `cdns2-debug.h`, USB chapter 9 types, and trace event macro support.

## Integration Points
The integration point is the kernel tracing subsystem. Other CDNS2 source files include `cdns2-trace.h` to get trace helper declarations, while this source file provides the generated definitions. The file must be built once with the CDNS2 driver objects; duplicating `CREATE_TRACE_POINTS` in another unit would cause duplicate tracepoint definitions.

## Risks
The main risk is build/linkage correctness. Removing this file or excluding it from the build would leave tracepoint references unresolved. Defining `CREATE_TRACE_POINTS` in multiple CDNS2 units would create duplicate symbols. Because the source is intentionally tiny, functional tracepoint risks are mostly in `cdns2-trace.h`.

## Test and Build Signals
Build success is the primary signal: the CDNS2 tracepoint symbols should link without duplicate or missing definitions. Runtime signals include the presence of CDNS2 events under the kernel tracing event hierarchy and successful enablement of request, IRQ, TRB, ring, and endpoint trace events while exercising gadget enumeration and transfers.
