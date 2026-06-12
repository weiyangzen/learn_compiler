# Research: sources/linux/include/linux/usb/serial.h

## Purpose
Defines the USB serial core API used by converter drivers, tty integration, generic read/write helpers, console support, and module registration macros.

## Important APIs/Data Structures
`struct usb_serial_port` stores per-port tty state, endpoint addresses, interrupt/bulk URBs and buffers, write FIFO, counters, flags, work item, sysrq state, and embedded device. `struct usb_serial` stores the USB device/interface, driver type, sibling interface, suspend/disconnect state, port array, kref, disconnect mutex, and private data. `struct usb_serial_endpoints` reports discovered endpoints. `struct usb_serial_driver` is the converter callback table for probe/attach/release, PM, tty operations, modem control, termios, URB callbacks, read processing, and write-buffer preparation.

## Control Flow
USB serial drivers register one or more `usb_serial_driver`s. On USB probe, the core matches IDs, allocates `usb_serial` and ports, maps endpoints, calls probe/calc/attach/port_probe, and registers tty ports. TTY open/write/ioctl paths dispatch to driver callbacks or generic helpers. URB completions feed read processing and write completion. Disconnect and PM paths call driver cleanup and suspend/resume callbacks.

## Dependencies
Depends on USB core, tty, kref, mutex, kfifo, serial counters, workqueues, optional console and magic sysrq support.

## Integration Points
Integrates USB device drivers with the Linux tty layer, USB driver registration, dynamic IDs, console support, generic URB-based serial I/O, and bus/device model exposure.

## Risks
Disconnect races require careful use of `disc_mutex`, krefs, and port state. URB callbacks can run concurrently with tty close and suspend. Generic helpers depend on endpoint arrays and free-bitmaps being initialized correctly. Console write errors are rate-limited by `dev_err_console` to avoid loops.

## Test/Build Signals
Signals include converter driver registration, probe with multiple ports, tty open/close/write/read, throttling, modem control, suspend/resume/reset_resume, disconnect during I/O, console/sysrq paths, and generic helper fallback behavior.
