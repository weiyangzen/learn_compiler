# Research: sources/linux/drivers/usb/serial/ipw.c

## Purpose
This file implements the USB serial driver for the IPWireless 3G UMTS TDD modem identified by vendor `0x0bc3` and product `0x0001`. It provides a single tty port for AT-command and PPP-style operation by sending a small sequence of vendor control requests around the generic `usb-wwan` bulk data path.

## Important APIs and Data Structures
The driver registers `ipw_device`, a `struct usb_serial_driver` with one port, `ipw_open()`, `ipw_close()`, `ipw_attach()`, `ipw_release()`, `usb_wwan_port_probe()`, `usb_wwan_port_remove()`, `ipw_dtr_rts()`, and `usb_wwan_write()`. `id_table` contains the single supported VID/PID pair.

Protocol constants define vendor request IDs such as `IPW_SIO_INIT`, `IPW_SIO_RXCTL`, `IPW_SIO_SET_BAUD`, `IPW_SIO_SET_LINE`, `IPW_SIO_SET_PIN`, `IPW_SIO_PURGE`, `IPW_SIO_HANDFLOW`, and `IPW_SIO_SETCHARS`, along with DTR/RTS values, RX bulk on/off values, baud encodings, and a hardcoded 16-byte flow-control initialization buffer. `ipw_attach()` allocates `struct usb_wwan_intf_private` and initializes its suspend lock for the shared `usb-wwan` helpers.

## Control Flow
At attach time the driver allocates the `usb-wwan` interface private object and stores it on the serial interface. Open sends `IPW_SIO_INIT` to endpoint 0, clears halts on the bulk IN and OUT pipes, calls `usb_wwan_open()` to start the standard WWAN read/write machinery, sends `IPW_SIO_RXCTL` with `IPW_RXBULK_ON` to enable device-to-host bulk transmissions, and sends `IPW_SIO_HANDFLOW` with the 16-byte flow-control buffer. Errors in the control messages are logged but, except for allocation failure of the flow buffer, open proceeds and returns zero.

`ipw_dtr_rts()` translates USB serial DTR/RTS changes into two `IPW_SIO_SET_PIN` control messages, one for DTR and one for RTS. Close sends `IPW_SIO_PURGE` with value `0x03`, sends `IPW_SIO_RXCTL` with `IPW_RXBULK_OFF`, logs any errors, and then calls `usb_wwan_close()`.

## Dependencies
The file depends on the Linux USB serial core, `usb-wwan.h` helper infrastructure, USB vendor control messages, bulk endpoint halt clearing, tty types, spinlocks, module registration, and kernel allocation APIs. It includes many protocol constants inferred from reverse engineering rather than from a public device header.

## Integration Points
The driver integrates with the USB serial framework for enumeration and tty creation, and with `usb-wwan` for port-private allocation and generic bulk I/O. The vendor control requests are the device-specific integration layer that opens and closes receive flow and modem control. TTY DTR/RTS operations map to the modem's vendor pin-control protocol.

## Risks
Open logs but does not fail on several control-message errors, so users may see an apparently open tty with a modem that did not initialize, enable RX, or set flow control correctly. The code comments state that modem status lines are partly faked or not fully understood, and several baud/line-control constants are defined but unused in this implementation. Control-message timeouts are long, which can make open/close sluggish on broken hardware. The driver supports only one VID/PID and was tested narrowly according to its comments.

## Test and Build Signals
Build coverage requires `usb-wwan` helpers and USB serial core APIs. Runtime signals include allocation and cleanup of `usb_wwan_intf_private`, successful `IPW_SIO_INIT`, endpoint halt clearing, receive enable/disable control messages, initial handflow programming, DTR/RTS control requests, and normal write behavior through `usb_wwan_write()`. Negative tests should observe behavior when individual vendor requests fail, bulk endpoints are halted, or close occurs while reads are active.
