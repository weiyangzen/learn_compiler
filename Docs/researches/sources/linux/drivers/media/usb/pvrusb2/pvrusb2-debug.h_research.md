# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-debug.h

## Purpose
Defines the PVRUSB2 debug tracing variable, trace macro, and bitmask categories.

## Important APIs/Data Structures
- `extern int pvrusb2_debug` is the global debug mask.
- `pvr2_trace(msk, fmt, ...)` emits `pr_info()` messages when the mask is enabled.
- Trace bits cover info, errors, tolerance, state, controls, firmware, chips, I2C, encoder, buffer/data flow, debug interface, GPIO, and DVB feed activity.

## Control Flow
The macro performs a runtime bitmask test before logging. Callers choose the appropriate `PVR2_TRACE_*` bit for their subsystem.

## Dependencies
Relies on kernel logging macros and the actual definition of `pvrusb2_debug` elsewhere in the driver.

## Integration Points
Included broadly across PVRUSB2 modules to provide consistent debug categories. The debug interface and module parameter can expose or adjust the mask.

## Risks
High-noise trace bits can flood logs, especially data-flow or I2C traffic. The include-guard closing comment names a different header, a cosmetic maintenance risk.

## Test/Build Signals
Build confirms all trace masks compile. Runtime signal is enabling specific bits and seeing only the expected subsystem logs.
