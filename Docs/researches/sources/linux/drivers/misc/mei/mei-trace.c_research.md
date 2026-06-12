# Research: sources/linux/drivers/misc/mei/mei-trace.c

## Purpose
`mei-trace.c` instantiates MEI tracepoints declared in `mei-trace.h`.

## Important APIs/Data Structures
The file defines `CREATE_TRACE_POINTS` before including `mei-trace.h`. This causes the tracepoint definitions for MEI register reads, MEI register writes, and PCI config reads to be emitted exactly once.

## Control Flow
There is no runtime control flow in this file beyond tracepoint instantiation at build/link time. Runtime trace events are emitted by calls in hardware backend code, especially `hw-me.c` and `hw-txe.c`.

## Dependencies
It depends directly on `mei-trace.h` and indirectly on Linux tracepoint infrastructure. The source file must be compiled into the MEI module/core object so the declared tracepoints have storage.

## Integration Points
Hardware source files include `mei-trace.h` and call `trace_mei_reg_read()`, `trace_mei_reg_write()`, and `trace_mei_pci_cfg_read()`. This compilation unit provides the backing definitions for those tracepoint calls.

## Risks
Tracepoints must be instantiated in only one compilation unit. Removing this file or defining `CREATE_TRACE_POINTS` elsewhere can cause unresolved symbols or duplicate definitions.

## Test/Build Signals
Build signals are successful linking of tracepoint symbols. Runtime signals include visible events under the MEI trace system when tracing is enabled and register/config accesses occur.
