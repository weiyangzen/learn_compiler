# Research: sources/linux/drivers/usb/serial/bus.c

## Purpose
This file implements the USB serial bus type used for per-port driver binding and tty device registration. It is part of the shared `usbserial` core.

## Important APIs/Data Structures
- `usb_serial_bus_type` defines the `usb-serial` bus with match, probe, remove, and driver attribute groups.
- `usb_serial_device_match()` binds a port device to the already selected `usb_serial_driver`.
- `usb_serial_device_probe()` runs optional `port_probe()` and registers `ttyUSB<n>` through `tty_port_register_device()`.
- `usb_serial_device_remove()` unregisters the tty device and runs optional `port_remove()`.
- The `new_id` driver attribute exposes dynamic USB ID support.

## Control Flow
Core USB serial probing assigns a `usb_serial_driver` to each port before bus matching. The bus match routine simply checks that assignment. Probe takes a runtime-PM reference to avoid suspend races, invokes device-specific port setup, registers the tty, and releases PM. Remove similarly takes PM, unregisters tty, calls port cleanup, logs detach, and releases PM when possible.

## Dependencies
The file depends on the driver core bus API, tty port registration, USB runtime PM, USB dynamic ID helpers, and USB serial type-conversion helpers from `linux/usb/serial.h`.

## Integration Points
All USB serial device drivers in this directory integrate through this bus after USB-level probe. Dynamic IDs written through `new_id` are propagated to both the USB serial driver's dynid list and, when present, the underlying USB driver dynid list.

## Risks
The match function assumes the USB serial core has already assigned `port->serial->type`; wrong assignment earlier would bind the wrong port driver. `port_remove()` runs after tty unregister, so drivers must tolerate no new opens while cleaning private state.

## Test/Build Signals
Build signal is inclusion in `usbserial.o`. Runtime signals include `usb-serial` bus registration, `ttyUSB<n>` creation and removal messages, functioning `new_id` sysfs writes, and no runtime-PM suspend/resume races during port probe/remove.
