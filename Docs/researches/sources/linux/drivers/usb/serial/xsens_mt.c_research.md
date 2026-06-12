# Research: sources/linux/drivers/usb/serial/xsens_mt.c

## Purpose
This file implements a minimal USB serial binding for Xsens MT motion trackers. It exposes the device interface that carries serial data while rejecting unrelated interfaces on the same USB device.

## Important APIs/Data Structures
The USB ID table matches Xsens vendor ID `0x2639` and product IDs for MTi 10/20/30, MTi 100/200/300, and MTi-G-700 devices. The `xsens_mt_device` `usb_serial_driver` declares one serial port and a custom probe callback.

## Control Flow
`xsens_mt_probe()` checks the current alternate setting descriptor and returns success only for interface number `1`. Other interfaces return `-ENODEV`, preventing the USB serial driver from binding to non-serial interfaces. Data transfer behavior is otherwise inherited from the USB serial core's default behavior because no custom open, close, termios, or modem callbacks are installed.

## Dependencies
The file depends on the USB serial core, USB descriptor access, TTY/module headers, and `module_usb_serial_driver()` registration. It has no local header dependencies.

## Integration Points
The integration surface is the USB serial module registration and ID table. The probe callback is the key integration point for composite Xsens devices because it filters binding by interface number rather than just VID/PID.

## Risks
The driver assumes interface number `1` is stable across supported products and firmware versions. Because it relies on generic USB serial behavior, any device-specific line discipline, control, or reset needs are not handled here. A new product ID or changed interface layout would require updating this file.

## Test/Build Signals
Build signals are successful module compilation and generated USB modaliases. Runtime signals are that supported Xsens devices bind only on interface `1`, create one TTY port, and pass serial data through generic USB serial paths without binding failures on sibling interfaces.
