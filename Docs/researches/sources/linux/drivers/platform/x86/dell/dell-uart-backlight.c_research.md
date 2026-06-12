# Research: sources/linux/drivers/platform/x86/dell/dell-uart-backlight.c

## Purpose
This driver exposes the Dell All-In-One UART-attached backlight controller as a Linux backlight device. It is selected only when ACPI video backlight detection reports `acpi_backlight_dell_uart`, then creates and manually binds a serdev client for the `DELL0501` serial controller.

## Important APIs/data structures
`struct dell_uart_backlight` holds the serdev state, response buffer cursor, pending command, tracked power state, wait queue, mutex, and `backlight_device`. The command protocol uses framed byte messages with `DELL_SOF()`, command IDs for get version, get/set brightness, and set power, plus `dell_uart_checksum()`.

## Control flow
The platform probe locates the serdev controller, allocates a serdev device, registers the serdev driver, and attaches it manually because normal firmware matching is not available. The serdev probe opens UART at 9600 baud, queries firmware version, turns power on, reads brightness, and registers `dell_uart_backlight_ops`. Backlight updates send a brightness command first, then a power command if needed. Incoming bytes are accumulated in `dell_uart_bl_receive()`, validated for length, echoed command, and checksum, then wake the blocked sender.

## Dependencies
It depends on ACPI backlight arbitration, `serdev`, `../serdev_helpers.h`, wait queues, mutexes, and the backlight core. It assumes the Dell firmware protocol responds within `DELL_BL_TIMEOUT`.

## Integration points
User space sees a platform backlight named `dell_uart_backlight`. The driver also integrates with ACPI video policy so it does not fight native/GPU backlight providers.

## Risks
Protocol desynchronization, late bytes after timeouts, or unexpected response lengths cause I/O failures. Power status cannot be read from firmware, so the driver reports only its locally tracked power state.

## Test/build signals
Build coverage needs `CONFIG_BACKLIGHT_CLASS_DEVICE`, ACPI, platform-x86, and serdev support. Runtime signals are successful firmware version logging, brightness reads in range 0-100, no timeout messages, and working writes through the backlight sysfs attributes.
