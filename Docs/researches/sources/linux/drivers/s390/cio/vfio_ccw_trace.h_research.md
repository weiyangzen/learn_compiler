# Research: sources/linux/drivers/s390/cio/vfio_ccw_trace.h

## Purpose
`vfio_ccw_trace.h` declares tracepoints for vfio-ccw channel-path and FSM activity. It gives kernel tracing consumers structured visibility into subchannel IDs, path masks, FSM states/events, async command results, and I/O request failures.

## Important APIs/Data Structures
The header defines four `TRACE_EVENT`s: `vfio_ccw_chp_event`, `vfio_ccw_fsm_async_request`, `vfio_ccw_fsm_event`, and `vfio_ccw_fsm_io_request`. Each event records subchannel identity fields and event-specific values such as mask, command, errno, function control, or error text.

## Control Flow
Call sites invoke generated trace functions. The trace header uses the standard trace include guard plus `TRACE_HEADER_MULTI_READ`, then sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` before including `trace/define_trace.h`.

## Dependencies
It depends on local `cio.h` for `struct subchannel_id` and on Linux tracepoint macros.

## Integration Points
The tracepoints are used by vfio-ccw driver, FSM, and inline dispatch code. `vfio_ccw_trace.c` instantiates and exports them.

## Risks
Trace payload field names and print formats are externally consumed by debugging and tracing workflows. The `errstr` field stores a pointer to static strings from call sites; dynamic string lifetime would be unsafe if added later without changing the event definition.

## Test/Build Signals
Build signals include successful trace header generation. Runtime signals include visible formatted events for CHP changes, FSM dispatch, async commands, and failed I/O request paths.
