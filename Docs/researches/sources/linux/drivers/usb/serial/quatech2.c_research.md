# Research: sources/linux/drivers/usb/serial/quatech2.c

## Purpose
`quatech2.c` implements the USB serial driver for Quatech second-generation USB-to-serial adapters, including single, dual, four-port, and eight-port RS232/RS422/RS485-capable product IDs. It exposes the adapters through the Linux USB serial core as `ttyUSB*` ports while handling Quatech-specific control requests, shared bulk-in routing, per-port write framing, modem status tracking, and line-status error accounting.

## Important APIs/data structures
The main registration object is `qt2_device`, a `struct usb_serial_driver` with callbacks for `calc_num_ports`, `attach`, `release`, `open`, `close`, `disconnect`, `port_probe`, `port_remove`, `write`, `write_room`, `set_termios`, `tiocmget`, `tiocmset`, `break_ctl`, `dtr_rts`, `tiocmiwait`, and `get_icount`. `id_table` maps Quatech product IDs to the module, while `qt2_device_details` maps product ID to port count.

`struct qt2_serial_private` holds a shared read URB, shared read buffer, and `current_port`, because incoming data for all ports arrives through one device-level stream. `struct qt2_port_private` holds each logical port's device port number, one write URB and buffer, a URB-in-use flag protected by `urb_lock`, cached `shadowLSR`/`shadowMSR` status bytes protected by `lock`, and a back pointer to `struct usb_serial_port`.

The driver uses Quatech vendor control requests such as `QT_OPEN_CLOSE_CHANNEL`, `QT2_GET_SET_UART`, `QT_SET_GET_REGISTER`, `QT2_BREAK_CONTROL`, `QT2_FLUSH_DEVICE`, and `QT2_GET_SET_QMCR`. Read-stream framing is identified by doubled `QT2_CONTROL_BYTE` bytes followed by status, port-change, flush, or escape commands.

## Control flow
Probe-time port count comes from `qt2_calc_num_ports()`, which looks up the USB product ID. `qt2_attach()` powers on the unit, allocates shared serial-private state, allocates the shared read buffer, fills the shared read URB against port 0's bulk-in endpoint, and immediately submits it. `qt2_port_probe()` allocates a per-port write buffer and URB, but all write URBs target the first port's bulk-out endpoint because data is multiplexed in the Quatech protocol.

`qt2_open()` sets the selected port to RS232 mode, sends an open-channel request, caches returned line and modem status, applies a default 9600 8N setting, records the device port, and then applies tty termios if present. `qt2_set_termios()` converts tty baud, word size, parity, and software/hardware flow-control settings into vendor requests. `qt2_close()` kills pending writes, flushes transmit and receive buffers, and sends the close-channel request.

Read completion enters `qt2_read_bulk_callback()`, which passes the data to `qt2_process_read_urb()` and then resubmits the shared read URB. `qt2_process_read_urb()` walks the multiplexed byte stream, decodes control escape sequences, updates per-port LSR/MSR state, switches `current_port` when a change-port record appears, and inserts ordinary bytes into the current port's tty flip buffer. `qt2_write()` builds a control header containing two escape bytes, the target device port, and the payload length, then submits the per-port write URB if it is not already busy.

## Dependencies
The file depends on Linux USB, tty, serial core, UART register definitions, unaligned little-endian helpers, and the USB serial generic helpers for modem wait and icount. It registers through `module_usb_serial_driver()`, so the USB serial core in `usb-serial.c` supplies tty driver plumbing, endpoint allocation, disconnect handling, autosuspend callbacks, and generic fallback operations.

## Integration points
The driver plugs into the USB serial core through `qt2_device`; the core calls its attach/probe/open/close/write and tty-control callbacks. TTY line discipline integration happens through `tty_insert_flip_char()`, `tty_insert_flip_string()`, `tty_flip_buffer_push()`, `tty_port_tty_wakeup()` via `usb_serial_port_softint()`, and `delta_msr_wait` wakeups when modem status deltas arrive. Userspace observes the result through `ttyUSB*`, modem-control ioctls, break control, termios changes, and wait-for-modem-line APIs.

## Risks
The largest risk is protocol parsing: malformed or truncated escape sequences can desynchronize multiplexed port routing or drop status data. The shared read URB means `current_port` correctness is critical for multi-port adapters. Write-side flow is one URB per port, so `write_room()` reports no capacity while a URB is busy and high-throughput behavior depends on callback progress. Vendor control-message failures during open, termios changes, flush, or close can leave hardware and tty state out of sync. The status update callbacks explicitly tolerate unbound ports, indicating that read data can arrive before all port-private pointers exist.

## Test/build signals
Compile coverage requires this file to build with the USB serial core and UART helper macros available. Runtime signals include successful binding for each listed Quatech product ID, correct number of `ttyUSB*` ports per product, successful open/close control messages, valid shared read URB resubmission, per-port data routing under concurrent traffic, `TIOCMGET/TIOCMSET` behavior for DTR/RTS/CTS/DSR/DCD/RI, break generation, and line-error counters for break/parity/frame/overrun conditions.
