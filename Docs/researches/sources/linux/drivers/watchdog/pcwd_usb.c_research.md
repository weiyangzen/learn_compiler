# Research: sources/linux/drivers/watchdog/pcwd_usb.c

## Purpose
This file implements the legacy USB Berkshire USB-PC Watchdog driver. It binds a HID-class USB device, sends watchdog commands via HID SET_REPORT control transfers, receives command responses through an interrupt IN URB, and exposes watchdog and temperature miscdevices.

## Important APIs/data structures
`struct usb_pcwd_private` stores USB device/interface pointers, interface number, interrupt buffer and URB, last command response bytes, command completion atomic, existence flag, and mutex. `usb_pcwd_send_command()` builds the six-byte HID report and waits for the interrupt response. `usb_pcwd_driver` is the USB driver for vendor/product `0x0c98:0x1140`. `usb_pcwd_fops` and `usb_pcwd_temperature_fops` implement legacy miscdevices.

## Control flow
Probe enforces one-card support, validates HID class and interrupt-IN endpoint, allocates private state, coherent interrupt buffer, and URB, submits the URB, marks the device present, stops the watchdog, reads firmware and DIP switches, selects/programs heartbeat, registers a reboot notifier, registers temperature and watchdog miscdevices, and stores interface data. The interrupt completion records command/data response bytes, marks command received, and resubmits the URB. Open starts and keepalives. Write scans for magic `V` and keepalives. Ioctls support status, temperature, set-options, timeout, keepalive, and time-left. Disconnect stops if allowed, marks the device absent, deregisters miscdevices/notifier, frees USB resources, and drops the global pointer.

## Dependencies
The driver depends on USB core, HID report requests, interrupt URBs, coherent USB buffers, mutexes, atomics, miscdevice registration, reboot notifiers, watchdog ioctl constants, and uaccess.

## Integration points
Userspace integration is through `/dev/watchdog` and `/dev/temperature`. Hardware integration is a HID-like command protocol: control OUT command reports and interrupt IN responses. Reboot notifier stops the watchdog on halt/down.

## Risks
The global `usb_pcwd_device` and miscdevice minor restrict support to one device. `usb_pcwd_send_command()` uses polling delays and a shared last-response buffer, so concurrent commands need higher-level serialization but the file operations mostly rely on global use. Disconnect races are partially handled with `disconnect_mutex` and `exists`, but file operations use the global pointer directly. Temperature is always registered because this USB model is assumed to have it.

## Test/build signals
Build signals include USB, HID constants, miscdevice, and watchdog ioctl support. Runtime signals include probe validation of the interrupt endpoint, URB resubmission, firmware/options logging, command acknowledgements for enable/disable/timeout, correct disconnect cleanup, and no command attempts after `exists` is cleared.
