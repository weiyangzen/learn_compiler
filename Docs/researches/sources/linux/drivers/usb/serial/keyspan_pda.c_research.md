# Research: sources/linux/drivers/usb/serial/keyspan_pda.c

## Purpose
This file implements the USB serial driver for Keyspan PDA, Xircom PGSDB9, and older Entrega single-port converters. It handles firmwareless fake ids, the real post-firmware device, interrupt-based receive/status messages, vendor control requests for baud and modem pins, and a custom transmit-room flow-control scheme.

## Important APIs/Data Structures
- `struct keyspan_pda_private` tracks the device-reported transmit room, an `unthrottle_work` item, and cached `usb_serial`/`usb_serial_port` pointers.
- `id_table_combined`, `id_table_std`, and `id_table_fake` split real and fake firmware-loading ids.
- `keyspan_pda_get_write_room()` uses vendor request `6` to query remaining transmit space.
- `keyspan_pda_request_unthrottle()` sends vendor request `7` with `KEYSPAN_TX_THRESHOLD` and rechecks room to avoid missed wakeups.
- TTY callbacks include `keyspan_pda_open`, `keyspan_pda_close`, `keyspan_pda_write`, `keyspan_pda_set_termios`, `keyspan_pda_break_ctl`, `keyspan_pda_tiocmget`, `keyspan_pda_tiocmset`, throttle/unthrottle hooks, and `keyspan_pda_dtr_rts`.

## Control Flow
Fake devices call `keyspan_pda_fake_startup()`, which holds the EZ-USB in reset, chooses firmware by vendor id, downloads it, releases reset, and returns without binding a tty port. Real devices allocate `keyspan_pda_private` during port probe and initialize the work item.

`keyspan_pda_open()` queries transmit room, stores it under the port lock, and submits the interrupt-in URB. Incoming interrupt messages enter `keyspan_pda_rx_interrupt()`: type `0` carries receive payload after the first byte, while type `1` carries status events. A tx-unthrottle status event restores room to at least `KEYSPAN_TX_THRESHOLD`, starts pending writes, and wakes the serial core.

Writes are buffered in the usb-serial write fifo. `keyspan_pda_write_start()` checks URB availability, fifo length, and cached tx room under `port->lock`, copies at most device room and bulk packet size into the write URB, decrements room, and submits. Completion restores the free bit, subtracts `tx_bytes`, and tries to start the next write. If a write exactly consumes cached room, work is scheduled to request a future unthrottle interrupt.

Termios handling currently changes only baud by mapping supported speeds to vendor indexes. Modem-control operations read and write a packed pin byte via vendor request `3`; DTR and RTS are outputs, and DCD/RI/DSR/CTS are mapped to `TIOCM_*`.

## Dependencies
The driver depends on the usb-serial core, tty flip buffers, kernel workqueues, spinlocks, kfifo-backed write buffering from the serial core, and EZ-USB firmware helpers from `linux/usb/ezusb.h`. It declares external firmware requirements through the module metadata for the fake-device path.

## Integration Points
`module_usb_serial_driver()` registers separate fake and real `usb_serial_driver` instances against the combined USB id table. Runtime tty integration is through usb-serial callbacks and through `usb_serial_port_softint()` wakeups when write room changes. Firmware upload integrates with EZ-USB renumeration so the real id can bind after the fake id disappears.

## Risks
- Transmit progress depends on the driver's cached `tx_room` matching the device ring buffer; missed unthrottle notifications or failed room queries can stall writes.
- The interrupt endpoint multiplexes data and status with minimal validation, so short or malformed packets must be ignored without corrupting tty input.
- Only baud is implemented in `set_termios`; parity, data bits, stop bits, and hardware flow-control comments describe limitations rather than full support.
- The firmware path is vendor-id based and uses old fake ids; missing firmware prevents device operation.
- Close must kill interrupt and write URBs before cancelling work because the receive interrupt can trigger writes.

## Test/Build Signals
Build signals include successful compilation with `linux/workqueue.h`, `linux/usb/ezusb.h`, and usb-serial APIs. Runtime tests should include fake-device firmware download, open/close, interrupt receive data, tx room exhaustion and unthrottle recovery, write completion wakeups, supported baud changes, break control, DTR/RTS toggles, modem-status reads, tty throttle/unthrottle, and disconnect during pending work or URBs.
