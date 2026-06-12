# Research: sources/linux/drivers/hid/hid-thrustmaster.c

## Purpose
Initializes Thrustmaster force-feedback steering wheels that enumerate as a generic "Thrustmaster FFB Wheel" by identifying the actual model over USB control transfers and sending the model-specific mode-switch request needed to expose full wheel functionality.

## Important APIs/Data Structures
- `struct tm_wheel_info`: model ID, switch value, and human-readable wheel name table for supported wheels.
- `struct tm_wheel_response`: packed interpretation of the model query response, with two observed packet layouts.
- `struct tm_wheel`: per-device state holding the USB device, shared URB, duplicated control requests, and model response buffer.
- `thrustmaster_interrupts()`: sends a fixed interrupt-message setup sequence used to avoid T300RS initialization crashes.
- `thrustmaster_model_handler()` and `thrustmaster_change_handler()`: asynchronous URB completion handlers for model detection and mode switch.

## Control Flow
`thrustmaster_probe()` rejects non-USB HID devices, parses and starts HID without generic force feedback, allocates `struct tm_wheel`, duplicates the model/change control requests, runs the interrupt setup sequence, and submits a control URB for request 73. `thrustmaster_model_handler()` validates the response type, extracts the model ID, looks it up in `tm_wheels_infos`, fills the change request's `wValue`, and resubmits the same URB as an OUT control transfer for request 83. Removal kills the URB, frees all allocated request/response state, and stops HID hardware.

## Dependencies
- Linux HID, USB, input, slab, and module infrastructure.
- USB control and interrupt helpers such as `usb_fill_control_urb()`, `usb_submit_urb()`, `usb_interrupt_msg()`, and endpoint validation.
- HID core probe/remove lifecycle and `hid_set_drvdata()` storage.

## Integration Points
- Binds only the USB device ID `0x044f:0xb65d`.
- Complements generic HID by switching the physical wheel out of its limited default mode; force-feedback handling is expected to be provided after the device re-enumerates or exposes richer reports.
- Uses `hid_hw_start(... & ~HID_CONNECT_FF)` to avoid generic force-feedback setup before the wheel is switched.

## Risks
- The model-response structure is based on observed behavior, so unknown response types or new wheel models stop initialization.
- The single URB is reused between the model query and mode switch; lifetime is protected by `usb_kill_urb()` on remove, but callback/device disconnect races remain important.
- `thrustmaster_interrupts()` assumes endpoint 1 is an interrupt OUT endpoint and has device-specific setup packets whose effects are not broadly documented.
- The table notes that TMX needs multiple control packets and is intentionally unsupported.

## Test/Build Signals
- Build coverage comes from compiling the HID driver and USB/HID APIs.
- Runtime signals are HID log messages for endpoint validation, model detection, switch submission, and URB completion status.
- Hardware-in-loop testing with listed T150/T300/T500 variants is the practical validation path.
