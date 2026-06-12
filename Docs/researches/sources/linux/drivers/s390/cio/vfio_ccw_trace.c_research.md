# Research: sources/linux/drivers/s390/cio/vfio_ccw_trace.c

## Purpose
`vfio_ccw_trace.c` instantiates and exports the vfio-ccw tracepoints declared in `vfio_ccw_trace.h`.

## Important APIs/Data Structures
The file defines `CREATE_TRACE_POINTS` before including the trace header, causing tracepoint storage and metadata to be generated. It exports `vfio_ccw_chp_event`, `vfio_ccw_fsm_async_request`, `vfio_ccw_fsm_event`, and `vfio_ccw_fsm_io_request` with `EXPORT_TRACEPOINT_SYMBOL()`.

## Control Flow
There is no runtime control flow beyond module/object initialization of tracepoint definitions. Call sites in the driver and FSM use the tracepoint functions created by the include.

## Dependencies
It depends entirely on `vfio_ccw_trace.h` and the Linux tracepoint infrastructure.

## Integration Points
`vfio_ccw_drv.c` traces channel-path events. `vfio_ccw_private.h` traces generic FSM events in its inline dispatch helper. `vfio_ccw_fsm.c` traces async and failed I/O request details.

## Risks
The `CREATE_TRACE_POINTS` pattern must appear in exactly one translation unit for the trace header. Exporting the symbols allows modular call sites or external trace consumers, so names are part of the observable tracing surface.

## Test/Build Signals
Build success confirms single tracepoint definition. Runtime signals are available events under the `vfio_ccw` trace system and successful symbol resolution for all tracepoint call sites.
