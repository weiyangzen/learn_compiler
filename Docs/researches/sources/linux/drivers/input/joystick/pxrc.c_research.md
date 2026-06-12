# Research: sources/linux/drivers/input/joystick/pxrc.c

## Purpose
This USB driver supports the Phoenix RC Flight Controller Adapter. It reads 8-byte interrupt reports and maps RC controller channels to input axes plus one button.

## Important APIs/data structures
`struct pxrc` stores the input device, USB interface, interrupt URB, PM/reset mutex, open state, and physical path. Key callbacks are `pxrc_usb_irq()`, `pxrc_open()`, `pxrc_close()`, suspend/resume, and pre/post reset handlers.

## Control flow
`pxrc_probe()` locates an interrupt endpoint, allocates managed state and transfer buffer, allocates/fills the URB, allocates/configures the input device, and registers it. Opening the input device submits the URB; the IRQ callback reports axes/buttons for 8-byte reports and resubmits the URB. Close, suspend, and pre-reset kill the URB; resume/post-reset resubmit if the device is open.

## Dependencies
The driver depends on USB core/input helpers, interrupt URBs, devm-managed resources, mutex cleanup guards, and input ABS/key APIs.

## Integration points
It registers USB driver `pxrc` for vendor `0x1781`, product `0x0898`. The input device uses USB-derived IDs and physical path, and exposes ABS_X/Y/RX/RY/RUDDER/THROTTLE/MISC plus BTN_A.

## Risks
`pxrc_disconnect()` is empty because resources are devm-managed, so correctness depends on input/URB teardown through device-managed cleanup and USB core ordering. The IRQ callback ignores packets not exactly 8 bytes. Axis byte mapping is fixed and has no calibration or range metadata beyond `0..255`.

## Test/build signals
Build with USB/input support. Runtime signals include endpoint discovery, successful URB submit on open, repeated 8-byte reports in evtest, proper suspend/resume with open device, and reset recovery through pre/post reset callbacks.
