# Research: sources/linux/drivers/tty/serdev/serdev-ttyport.c

## Purpose
Adapts an existing `struct tty_port` into a serdev controller so serial-attached device drivers can use serdev APIs through ordinary tty-backed UART drivers.

## Important APIs/Data Structures
`struct serport` stores the tty port, opened `struct tty_struct`, driver/index, and active flag. It installs `tty_port_client_operations` (`receive_buf`, `write_wakeup`) and `serdev_controller_ops` for write, open, close, baud, flow control, parity, wait-until-sent, modem control, and break control.

## Control Flow
`serdev_tty_port_register()` allocates a serdev controller, stores tty identity in `serport`, assigns tty client callbacks, and calls `serdev_controller_add()`. On open, it creates the tty via `tty_init_dev()`, calls the tty driver's open method, unlocks it, sets raw 8-bit termios with hardware flow control and `CLOCAL`, then marks the port active. Receive callbacks forward bytes to `serdev_controller_receive_buf()`, and write wakeups complete serdev writes.

## Dependencies
Depends on tty core, tty driver operations, tty termios helpers, tty port client callbacks, and serdev core controller APIs.

## Integration Points
Serial drivers register their tty ports through `serdev_tty_port_register()`. Serdev clients then call core APIs, which this file translates into tty operations such as `write`, `tiocmget`, `tiocmset`, `break_ctl`, and `tty_set_termios()`.

## Risks
The bridge assumes the tty driver has usable open/close/write methods and that the tty remains valid while active. Termios changes are not rolled back on close. `SERPORT_ACTIVE` gates RX/TX callbacks, so ordering around close and pending write wakeups matters.

## Test/Build Signals
Build requires `CONFIG_SERIAL_DEV_CTRL_TTYPORT`. Runtime checks include controller registration from a UART tty port, serdev client open/write/read, baud/parity/flow changes, modem control passthrough, and unregister restoring `tty_port_default_client_ops`.
