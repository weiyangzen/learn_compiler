# Research: sources/linux/drivers/tty/tty_port.c

## Purpose
`tty_port.c` implements generic `struct tty_port` helpers for driver writers. It manages flip-buffer delivery, device registration linkage, port references, transmit buffers, open and close accounting, carrier wait semantics, modem control helpers, hangup behavior, and the generic open/close/install callbacks used by many TTY drivers.

## Important APIs/data structures
Important APIs include `tty_port_init()`, `tty_port_link_wq()`, `tty_port_link_device()`, `tty_port_register_device_attr()`, `tty_port_register_device_attr_serdev()`, `tty_port_unregister_device()`, `tty_port_alloc_xmit_buf()`, `tty_port_free_xmit_buf()`, `tty_port_destroy()`, `tty_port_put()`, `tty_port_tty_get()`, `tty_port_tty_set()`, `tty_port_hangup()`, `__tty_port_tty_hangup()`, `tty_port_tty_wakeup()`, `tty_port_carrier_raised()`, `tty_port_raise_dtr_rts()`, `tty_port_lower_dtr_rts()`, `tty_port_block_til_ready()`, `tty_port_close_start()`, `tty_port_close_end()`, `tty_port_close()`, `tty_port_install()`, and `tty_port_open()`.

Key structures are `struct tty_port`, `struct tty_port_operations`, `struct tty_port_client_operations`, `struct tty_struct`, flip buffers, wait queues `open_wait` and `delta_msr_wait`, port `mutex`, `buf_mutex`, `lock`, kref, `xmit_fifo`, and flags such as initialized and active state.

## Control flow
Initialization zeroes the port, initializes flip buffers, locks, wait queues, default delays, default client operations, and kref. Registration helpers link the port to a TTY driver index, optionally register through serdev, then create the TTY device node. Receive and lookahead defaults obtain the current TTY and line discipline and deliver data with `tty_ldisc_receive_buf()`.

Open increments `port->count`, associates the TTY, activates hardware once under `port->mutex`, marks the port initialized, and calls `tty_port_block_til_ready()` to implement blocking carrier wait, DTR/RTS raise, `O_NONBLOCK`, hangup, and signal behavior. Close uses `tty_port_close_start()` to decrement counts, wait for output drain, and flush ldisc buffers; the last close shuts down hardware, marks I/O error, wakes blocked opens, clears active state, and drops the TTY association.

## Dependencies
The file depends on TTY buffer code, line-discipline references, serdev registration, TTY device registration from `tty_io.c`, termios baud and CLOCAL/HUPCL helpers, wait queues, kfifo/page allocation, and driver-supplied port operations.

## Integration points
Drivers use these helpers from `tty_operations.open`, `close`, `hangup`, and `install`. `tty_io.c` expects a valid `tty->port` after install. `tty_buffer` uses the port client operations to deliver receive data and write wakeups. Serdev-capable serial drivers use the register/unregister helpers to choose between TTY and serdev consumers.

## Risks
Open/close accounting is delicate because hangup can zero counts while another opener is sleeping. Blocking open drops and reacquires the TTY lock, so state must be rechecked. Driver callbacks for `activate`, `shutdown`, `carrier_raised`, and `dtr_rts` must obey the locking expectations. Destroying a port while `port->itty` or `port->tty` is still live risks use-after-free. `write_room` guarantees depend on transmit-buffer accounting being accurate.

## Test/build signals
Runtime coverage should include blocking and nonblocking serial opens, carrier detect transitions, `CLOCAL`, `HUPCL`, interrupted opens, close drain delays, hangup while opens are blocked, serdev versus TTY registration, flip-buffer receive delivery, write wakeups, and driver unload after all port references are dropped.
