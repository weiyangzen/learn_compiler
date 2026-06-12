# Research: sources/linux/drivers/net/wireless/mediatek/mt76/usb_trace.c

## Purpose
This file instantiates USB-specific mt76 tracepoints declared in `usb_trace.h`.

## Important APIs/Data Structures
It defines `CREATE_TRACE_POINTS` and includes `usb_trace.h`, causing tracepoint storage for USB register and URB events to be generated.

## Control Flow
There is no hand-written runtime control flow. Kernel trace macros generate the tracepoint registration/metadata code during compilation.

## Dependencies
Dependencies include Linux module support, tracepoint infrastructure, and the declarations in `usb_trace.h`. The `__CHECKER__` guard avoids sparse/checker issues.

## Integration Points
`usb.c` emits these events for USB vendor register access and URB submission/completion, giving runtime visibility into the USB bus backend.

## Risks
Like all trace instantiation files, only one translation unit should define `CREATE_TRACE_POINTS` for this trace system. Missing this file would leave USB tracepoint declarations unresolved.

## Test/Build Signals
Build of `usb_trace.o` is the primary signal. Runtime validation is the presence of `mt76_usb` trace events when kernel tracing is enabled.
