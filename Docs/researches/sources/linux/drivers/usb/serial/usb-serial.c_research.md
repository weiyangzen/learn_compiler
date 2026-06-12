# Research: sources/linux/drivers/usb/serial/usb-serial.c

## Purpose
`usb-serial.c` is the core USB serial framework. It owns the `ttyUSB` tty driver, minor allocation, USB serial driver registration, endpoint discovery, USB interface probe/disconnect, tty operation dispatch, power-management coordination, and fallback to generic USB serial operations for subdrivers.

## Important APIs/data structures
Global state includes `serial_minors` for mapping tty minor numbers to `struct usb_serial_port`, `table_lock` for driver/minor registration, `usb_serial_driver_list` for registered subdrivers, and `usb_serial_tty_driver` for the `ttyUSB` major. The core manipulates `struct usb_serial`, `struct usb_serial_port`, `struct usb_serial_driver`, and `struct usb_serial_endpoints`.

Important exported APIs include `usb_serial_port_get_by_minor()`, `usb_serial_claim_interface()`, `usb_serial_put()`, `usb_serial_suspend()`, `usb_serial_resume()`, `__usb_serial_register_drivers()`, and `usb_serial_deregister_drivers()`. Internal tty operations are collected in `serial_ops`, and tty-port operations are collected in `serial_port_ops`.

## Control flow
Module init allocates and registers the `ttyUSB` driver, registers the USB serial bus, installs tty operations, and registers the generic USB serial driver. Subdriver modules call `__usb_serial_register_drivers()`, which creates a backing `struct usb_driver`, registers it with suspend/resume/probe/disconnect callbacks, registers each `usb_serial_driver` on the USB serial bus, then attaches the USB ID table.

On USB probe, `usb_serial_probe()` finds the matching registered serial subdriver, creates a `struct usb_serial`, optionally calls the subdriver `probe`, discovers bulk and interrupt endpoints, allows `calc_num_ports` to adjust the port count and endpoint ordering, allocates port objects, allocates URBs/buffers/FIFOs for endpoints, calls subdriver `attach`, allocates tty minors, adds per-port devices, and initializes the USB serial console for the first port.

TTY open begins with `serial_install()`, which maps tty index to a port, takes serial and module references, and allows first-open termios initialization. `serial_port_activate()` checks disconnect state, takes an autopm reference, and calls the subdriver's `open`. Normal tty operations dispatch to subdriver methods for write, write room, chars in buffer, throttle, unthrottle, ioctl, termios, break, modem control, wait-until-sent, and icount. Shutdown, close, hangup, and cleanup drop references and call close paths.

Disconnect marks the serial object disconnected, hangs up ttys, poisons URBs, wakes modem-status waiters, removes port devices, calls subdriver disconnect, releases sibling interfaces, and drops the serial reference. Suspend calls the subdriver suspend then poisons URBs; resume unpoisons URBs and calls subdriver resume or generic resume. Reset resume requires explicit subdriver support or marks the interface for rebinding.

## Dependencies
The core depends on the Linux USB core, tty core, tty port layer, IDR minor allocator, driver model, module references, PM callbacks, USB serial bus support, generic USB serial helpers, and console integration. Subdrivers depend on this file for registration and default operations.

## Integration points
Every other USB serial driver in this subset integrates through `struct usb_serial_driver` callbacks registered here. The core is the bridge between USB device/interface events and tty userspace. It also provides dynamic ID matching through bus support, sibling interface claiming, per-port sysfs attributes such as `port_number`, autosuspend coordination, and generic operation injection through `usb_serial_operations_init()`.

## Risks
Lifetime management is central: minor lookup, module references, `kref`, disconnect flags, tty cleanup, and device reference release must stay balanced. Endpoint allocation partially initializes port objects, so error unwinding has to avoid leaks. Subdrivers can reorder endpoints or claim sibling interfaces, increasing probe complexity. Suspend counts across sibling interfaces must stay correct. Generic fallback injection is convenient but can hide missing callbacks in subdrivers until runtime. Reset resume without subdriver support forces rebind, which can disrupt userspace sessions.

## Test/build signals
Build signals include successful registration of the tty driver, USB serial bus, generic driver, exported symbols, and PM callbacks. Runtime validation should cover subdriver registration/deregistration, dynamic device binding, endpoint discovery for bulk and interrupt endpoints, port minor allocation and release, tty open/read/write/close/hangup, disconnect during open I/O, sibling-interface devices, suspend/resume and reset-resume paths, generic fallback operations, per-port sysfs device creation, and cleanup after probe failures at each allocation stage.
