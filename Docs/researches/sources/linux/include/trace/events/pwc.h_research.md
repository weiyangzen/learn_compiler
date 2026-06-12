# Research: sources/linux/include/trace/events/pwc.h

## Purpose
Defines the `pwc` trace system for Philips webcam USB handler entry and exit diagnostics.

## Important APIs/Data Structures
`pwc_handler_enter` and `pwc_handler_exit` record USB device/interface context and handler-specific values for the pwc driver.

## Control Flow
The driver emits an enter event at handler start and an exit event with result/status on return. Trace assignments snapshot USB identity and status fields.

## Dependencies
Includes `linux/usb.h` and `linux/tracepoint.h`.

## Integration Points
PWC driver code can correlate USB callback execution with errors or timing by enabling `pwc:*` trace events.

## Risks
Driver-specific handler values need matching knowledge from the call site. USB device identity can expose attached hardware. Entry/exit imbalance indicates early returns or missing instrumentation.

## Test/Build Signals
Build validates USB type visibility. Runtime signals are paired handler enter/exit events while using a supported pwc webcam.
