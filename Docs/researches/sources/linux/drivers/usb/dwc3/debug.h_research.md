# Research: sources/linux/drivers/usb/dwc3/debug.h

## Purpose
`debug.h` provides lightweight stringification and event-decoding helpers for DWC3 trace, debug, and debugfs users. It converts numeric mode, command, link-state, TRB, endpoint, and device event values into stable human-readable strings without requiring separate C objects.

## Important APIs/Data Structures
The file exposes static inline helpers such as `dwc3_mode_string()`, `dwc3_gadget_ep_cmd_string()`, `dwc3_gadget_generic_cmd_string()`, `dwc3_gadget_link_string()`, `dwc3_gadget_hs_link_string()`, `dwc3_trb_type_string()`, `dwc3_ep0_state_string()`, `dwc3_gadget_event_string()`, `dwc3_ep_event_string()`, `dwc3_gadget_event_type_string()`, `dwc3_decode_event()`, `dwc3_ep_cmd_status_string()`, and `dwc3_gadget_generic_cmd_status_string()`. It also declares or stubs the debugfs lifecycle functions based on `CONFIG_DEBUG_FS`.

The helpers consume constants and packed event structures from `core.h`, especially `enum dwc3_link_state`, `enum dwc3_ep0_state`, `struct dwc3_event_devt`, `struct dwc3_event_depevt`, and `union dwc3_event`.

## Control Flow
All decoding is table-like `switch` logic. `dwc3_decode_event()` copies a raw 32-bit event into `union dwc3_event`, checks whether the event is device-specific, and dispatches either to device-event formatting or endpoint-event formatting. Endpoint-event formatting prefixes the endpoint number and direction, then decodes transfer complete, in-progress, not-ready, FIFO, stream, and endpoint-command-complete cases, including EP0 phase annotations.

For debugfs integration, `CONFIG_DEBUG_FS` controls whether the real `dwc3_debugfs_*()` functions are externally declared or replaced with empty inline functions. This keeps core/gadget call sites independent of the debugfs build option.

## Dependencies
`debug.h` includes `core.h` and therefore depends on the DWC3 register, event, TRB, and endpoint constants. It uses kernel string formatting helpers such as `snprintf()` and `scnprintf()` through the included kernel headers from `core.h`.

## Integration Points
`debugfs.c` uses these helpers for mode and link-state display and TRB ring dumps. Gadget and event-handling code can use the same helpers for traces, logs, or diagnostics. The header is intentionally inline so call sites do not need a separate debug object file when debugfs is disabled.

## Risks
String mappings can fall behind hardware definitions if new event, command, TRB, or link-state values are added elsewhere. `dwc3_decode_event()` relies on the packed bitfield interpretation in `core.h`; compiler/layout assumptions must remain valid for the target kernel. Because unknown values often map to `"UNKNOWN"`, unsupported hardware events may be visible only as degraded diagnostics rather than build failures.

## Test/Build Signals
Compile with `CONFIG_DEBUG_FS=y` and disabled to verify declarations and stubs both work. Runtime signals include meaningful debugfs `link_state`, `trb_ring`, and trace output, correct EP0 phase strings during control transfers, and no truncated or malformed event strings for common device and endpoint events.
