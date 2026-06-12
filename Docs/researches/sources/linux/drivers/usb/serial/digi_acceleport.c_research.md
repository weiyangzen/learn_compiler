# Research: sources/linux/drivers/usb/serial/digi_acceleport.c

## Purpose

`digi_acceleport.c` implements the Linux USB serial driver for Digi AccelePort USB-2 and USB-4 adapters. It registers two `usb_serial_driver` instances, `digi_2` and `digi_4`, which expose the user serial ports while reserving an extra USB endpoint/port for out-of-band control and status traffic.

The driver translates tty operations into Digi-specific 4-byte commands for baud rate, framing, flow control, modem outputs, receive enable, breaks, FIFO flush, and transmit-idle polling. User payload bytes are sent as in-band `DIGI_CMD_SEND_DATA` packets on the target serial port, while control and status commands are sent through the out-of-band port.

## Important APIs and Data Structures

- `struct digi_serial` stores device-wide state: a spinlock, the out-of-band `usb_serial_port`, its index, and a one-shot `ds_device_started` flag.
- `struct digi_port` stores per-port state: spinlock, Digi logical port number, small buffered output data, write-URB ownership, cached modem signals, transmit-idle state, throttle state, wait queues, and a back pointer to the USB serial port.
- `digi_acceleport_2_device` and `digi_acceleport_4_device` bind IDs `0x05c5:0x0002` and `0x05c5:0x0004`, set different numbers of user/OOB endpoints, and install the tty/USB callbacks.
- `digi_write_oob_command()` sends 4-byte-aligned control commands on the OOB port and waits for the OOB write URB to become free.
- `digi_write_inb_command()` sends in-band commands on a user port, preserving command boundaries and flushing any buffered payload first.
- `digi_set_modem_signals()` maps `TIOCM_DTR` and `TIOCM_RTS` to Digi `SET_DTR_SIGNAL` and `SET_RTS_SIGNAL` OOB commands and updates the cached modem state.
- `digi_set_termios()` builds OOB command batches from tty termios changes.
- `digi_read_inb_callback()` and `digi_read_oob_callback()` decode device packets and feed tty/modem state.

## Control Flow

Module registration uses `module_usb_serial_driver(serial_drivers, id_table_combined)`. On attach, `digi_startup()` allocates `struct digi_serial`, identifies the OOB port as `serial->type->num_ports`, initializes that port private state, and stores the serial-private pointer. Normal ports are initialized through `digi_port_probe()`.

Open first calls `digi_startup_device()`, which submits read URBs for every user port plus the OOB port exactly once. `digi_open()` then enables automatic input-signal reporting on the logical port, flushes FIFOs, and applies tty termios by forcing a full difference against an inverted `not_termios`.

Writes enter `digi_write()`. The driver wraps user data as `[DIGI_CMD_SEND_DATA][length][payload]`, limits the packet to bulk-out capacity and 64 payload bytes, and serializes the single write URB through `dp_write_urb_in_use`. Single-byte writes can be staged in `dp_out_buf` while the URB is busy. `digi_write_bulk_callback()` clears the busy flag, drains staged bytes if possible, and wakes the tty layer when the port can accept more data.

Close waits for transmit idle using an in-band `DIGI_CMD_TRANSMIT_IDLE` command and an OOB response, disables flow control and receive, disables automatic signal reporting, flushes FIFOs, kills the write URB, and clears local busy flags.

Bulk read completion routes OOB traffic to `digi_read_oob_callback()` and user-port traffic to `digi_read_inb_callback()`. In-band receive packets carry opcode, length, a status byte, and data; the status byte is translated into tty flags and line counters. OOB packets are 4-byte records carrying opcode, line, status, and value; they update modem signals, wake transmit-idle waiters, or wake FIFO flush waiters.

## Dependencies

This file depends on core kernel USB serial and tty APIs: `struct usb_serial_driver`, `usb_submit_urb()`, `usb_kill_urb()`, `usb_get_serial_data()`, `usb_get_serial_port_data()`, tty flip buffers, tty modem-control flags, spinlocks, mutexes, wait queues, and jiffies timeouts. It does not include a companion local header; the Digi protocol constants are defined in this file.

It relies on the USB serial core to allocate URBs and ports according to `num_ports`, `num_bulk_in`, and `num_bulk_out`. The extra OOB port convention is local to this driver and is encoded through `serial->type->num_ports`.

## Integration Points

- USB device matching uses `id_table_combined`, plus per-driver ID tables for the two- and four-port variants.
- Tty operations integrate through `.open`, `.close`, `.write`, `.write_room`, `.chars_in_buffer`, `.throttle`, `.unthrottle`, `.set_termios`, `.break_ctl`, `.tiocmget`, `.tiocmset`, and `.dtr_rts`.
- USB callbacks integrate through `.read_bulk_callback` and `.write_bulk_callback`, rather than only using the generic helpers, because the Digi packet format includes command/status framing.
- Modem-control waits integrate with `delta_msr_wait` indirectly by updating cached `dp_modem_signals` and waking tty writers when CTS changes under hardware flow control.

## Risks

- The OOB port is represented as a normal `usb_serial_port` beyond the user-visible count. Any mismatch between `num_ports`, endpoint counts, and `ds_oob_port_num` can break startup or route data to the wrong callback.
- `digi_write_oob_command()` and `digi_write_inb_command()` rely on wait/lock sequencing around `dp_write_urb_in_use`; missed wakeups or early returns while unlocked can leave callers blocked or state stale.
- In-band command batching requires 4-byte command alignment and no packet splits. Changes to write sizing can violate the device protocol.
- Throttled input deliberately stops read-URB resubmission until unthrottle restarts it, so throttle-state bugs can permanently stall receive.
- Close uses timeouts and OOB responses for transmit-idle and FIFO flush; disconnected or nonresponsive devices may only be bounded by those timeout paths.

## Test and Build Signals

Build coverage should include this file as a USB serial kernel module with `CONFIG_USB_SERIAL` and the Digi driver option enabled. Compiler warnings around pointer casts, locking annotations, and callback prototypes are meaningful because most state is callback-driven.

Runtime smoke signals are device probe for both USB-2 and USB-4 IDs, successful creation of the expected number of ttyUSB ports, open/close without URB submission errors, data transfer in both directions, `stty` changes for baud/parity/flow control, `TIOCMGET/TIOCMSET` behavior, break handling, and suspend/disconnect while reads and writes are active.
