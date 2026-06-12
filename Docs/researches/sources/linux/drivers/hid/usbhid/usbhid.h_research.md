# Research: sources/linux/drivers/hid/usbhid/usbhid.h

## Purpose
`usbhid.h` is the internal USB HID driver header for the USB-specific state and helper APIs shared by source files under `drivers/hid/usbhid`. It defines the USB HID runtime state object, I/O flag bits, and small helper interfaces used by hiddev and other USB HID code.

## Important APIs/data structures
- `usbhid_init_reports(struct hid_device *hid)` initializes device reports through USB HID control traffic.
- `usbhid_find_interface(int minor)` maps a hiddev minor to a `struct usb_interface`.
- `struct usbhid_device` stores USB/HID runtime state: the owning HID device and USB interface, interface number, buffer sizes, interrupt-in URB/buffer, control URB/request/fifo/buffer, output URB/fifo/buffer, synchronization primitives, I/O flags, retry timer, reset work, and wait queue.
- I/O flag bit numbers include `HID_CTRL_RUNNING`, `HID_OUT_RUNNING`, `HID_IN_RUNNING`, `HID_RESET_PENDING`, `HID_SUSPENDED`, `HID_CLEAR_HALT`, `HID_DISCONNECTED`, `HID_STARTED`, `HID_KEYS_PRESSED`, `HID_NO_BANDWIDTH`, `HID_RESUME_RUNNING`, `HID_OPENED`, and `HID_IN_POLLING`.
- `hid_to_usb_dev(hid_dev)` converts a HID device's parent hierarchy to its underlying `struct usb_device`.

## Control flow
- The header has no executable control flow. It describes shared state used by implementation files that schedule URBs, queue control/output reports, manage start/stop/open/close transitions, and recover from USB errors.
- The flag definitions are consumed as bit positions in `usbhid_device.iofl`, allowing USB HID code to coordinate interrupt, control, output, reset, suspend, and polling state.

## Dependencies
- Includes kernel types, allocation, list, mutex, timer, wait queue, workqueue, and input headers.
- Depends on HID core declarations being visible to consumers for `struct hid_device`, `struct hid_control_fifo`, and `struct hid_output_fifo`.
- Depends on USB device/interface types through consumers and the `hid_to_usb_dev` macro.

## Integration points
- Included by `hiddev.c` and other USB HID implementation files that need access to `struct usbhid_device` or USB HID helper APIs.
- `struct hid_device->driver_data` is expected to point at a `struct usbhid_device` for USB HID devices, and hiddev uses that to read interface/minor metadata.
- The conversion macro is used where HID-level code needs USB descriptors, strings, bus numbers, or product/vendor information.

## Risks
- `struct usbhid_device` is shared internal state; layout changes affect multiple USB HID implementation files and any assumptions about lifetime and locking.
- The `hid_to_usb_dev` macro assumes the HID device parent hierarchy is USB shaped. It must only be used for USB-backed HID devices.
- The I/O flags are raw bit positions rather than typed flags; adding or reusing a value incorrectly can corrupt state-machine behavior.
- FIFO head/tail fields are small unsigned chars sized around `HID_CONTROL_FIFO_SIZE`; queue logic in implementation files must preserve wraparound assumptions.

## Test/build signals
- Build signals are cross-file: all usbhid implementation files should compile after any signature, flag, or structure changes.
- Runtime validation should cover open/close, interrupt-in polling, control report traffic, output report traffic, suspend/resume, reset recovery, stalled endpoints, and disconnect.
- hiddev-specific tests should confirm `usbhid_find_interface` and `hid_to_usb_dev` usage remain correct for USB HID character devices.
