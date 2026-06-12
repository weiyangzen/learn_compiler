# Research: sources/linux/drivers/usb/serial/xr_serial.c

## Purpose
This file implements the MaxLinear/Exar USB-to-serial driver for XR21V141x, XR21B14xx, and XR2280x families. It provides UART enable/disable, FIFO reset, line coding, modem GPIO control, break control, hardware/software flow control, and RS-485 configuration on top of USB serial and CDC-style interfaces.

## Important APIs/Data Structures
`struct xr_type` describes chip-family register width, USB request encoding, register addresses, feature flags, and optional family-specific hooks. `xr_types[]` supplies entries for `XR21V141X`, `XR21B142X`, `XR21B1411`, and `XR2280X`. `struct xr_data` stores the selected type, channel number, and current `serial_rs485` settings per port.

Low-level register helpers are `xr_set_reg()`, `xr_get_reg()`, and UART/UM wrappers. Serial callbacks include `xr_open()`, `xr_close()`, `xr_set_termios()`, `xr_break_ctl()`, `xr_tiocmget()`, `xr_tiocmset()`, `xr_dtr_rts()`, and `xr_ioctl()`.

## Control Flow
`xr_probe()` parses CDC descriptors, finds the union slave data interface, claims it, and stores the type ID from USB match data. `xr_port_probe()` allocates `xr_data`, computes channel numbering, optionally marks the custom-driver register active, and initializes GPIO mode/direction.

Open resets FIFOs, enables the UART, applies termios settings, then calls `usb_serial_generic_open()`. Close shuts generic I/O down and disables the UART. Termios changes use either XR21V141x-specific register programming or CDC `SET_LINE_CODING`, then call `xr_set_flow_mode()` to adjust GPIO mode and hardware/software/RS-485 flow state.

RS-485 ioctls copy sanitized `serial_rs485` data to and from userspace under the termios rwsem. Modem control reads active-low GPIO status and writes active-low GPIO set/clear registers.

## Dependencies
The driver depends on the USB serial core, USB control transfers, CDC descriptor parsing and line coding definitions, TTY/termios helpers, Linux serial RS-485 structures, and GPIO bitfield conventions encoded in the file.

## Integration Points
USB ID entries map devices to chip types through `driver_info`. The driver integrates with composite CDC devices by claiming the CDC data interface from the control interface. TTY integration is through standard USB serial callbacks plus RS-485 ioctls `TIOCGRS485` and `TIOCSRS485`.

## Risks
Register access details vary by chip type; wrong type selection affects every control path. Some chips require UART disablement while writing flow-control-related registers. GPIO pins are active low, so modem set/clear inversion is easy to regress. RS-485 support intentionally sanitizes to a limited subset of flags, and CDC requests can switch non-XR21V141x devices into CDC mode.

## Test/Build Signals
Build signals include successful compilation against USB CDC and serial APIs. Runtime checks should cover probe on each supported type, open/close, baud and line format changes, flow-control modes, GPIO modem signals, break control, RS-485 get/set ioctls, FIFO reset, and suspend-resume behavior through generic USB serial paths.
