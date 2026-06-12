# Research: sources/linux/drivers/usb/core/trace.h

## Purpose
`trace.h` declares usbcore trace events for USB device allocation and state transitions. It defines a reusable event class that records device name, speed, state, bus power budget, and authorization status.

## Important APIs/Data Structures
- `TRACE_SYSTEM usbcore` names the trace subsystem.
- `DECLARE_EVENT_CLASS(usb_core_log_usb_device, ...)` defines the payload and print format for USB-device events.
- `DEFINE_EVENT(..., usb_set_device_state, ...)` declares the state-change event.
- `DEFINE_EVENT(..., usb_alloc_dev, ...)` declares the allocation event.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace` support tracepoint code generation from `trace.c`.

## Control Flow
When included normally, the header provides tracepoint declarations. When included from `trace.c` with `CREATE_TRACE_POINTS`, the Linux trace framework emits the tracepoint definitions. The fast assignment captures fields from `struct usb_device`; printing converts speed and state enums with USB helper functions.

## Dependencies
- Tracepoint macros from `linux/tracepoint.h`.
- USB type and formatter helpers from `linux/usb.h`.
- A translation unit defining `CREATE_TRACE_POINTS` before including this header.

## Integration Points
- USB core allocation and device-state code can include this header and call the generated trace hooks.
- Userspace tracing tools consume these events under the `usbcore` trace system.

## Risks
- Trace payload fields must remain safe to read at the call sites; event arguments assume a valid `struct usb_device *`.
- The `__string(name, dev_name(&udev->dev))` field captures the current device name, so early allocation events depend on naming state at the call site.
- Include path settings are fragile if the file is moved.

## Test/Build Signals
- Compile coverage confirms trace macro expansion and generated include paths.
- Runtime tracing should show `usb_alloc_dev` and `usb_set_device_state` records with sensible speed/state strings and authorization status.
