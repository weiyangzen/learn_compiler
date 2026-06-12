# Research: sources/linux/drivers/tty/tty_ioctl.c

## Purpose
`tty_ioctl.c` implements common TTY ioctl support outside the main open/read/write core. It centralizes termios conversion and update logic, output drain and flush operations, software and hardware flow control helpers, legacy BSD terminal interfaces, and the default ioctl helper used by the `N_TTY` line discipline.

## Important APIs/data structures
Exported APIs include `tty_chars_in_buffer()`, `tty_write_room()`, `tty_driver_flush_buffer()`, `tty_unthrottle()`, `tty_wait_until_sent()`, `tty_termios_copy_hw()`, `tty_termios_hw_change()`, `tty_get_char_size()`, `tty_get_frame_size()`, `tty_set_termios()`, `tty_mode_ioctl()`, `tty_perform_flush()`, and `n_tty_ioctl_helper()`.

Important data structures are `struct tty_struct`, `struct ktermios`, legacy `struct termio`, optional `struct termios2`, `struct sgttyb`, `struct tchars`, `struct ltchars`, and the internal termios option bits `TERMIOS_FLUSH`, `TERMIOS_WAIT`, `TERMIOS_TERMIO`, and `TERMIOS_OLD`.

## Control flow
Simple buffer helpers call through optional driver methods and provide conservative defaults. Flow control uses `tty->throttle_mutex`, `TTY_THROTTLED`, and `tty->flow_change` to ensure safe throttle or unthrottle transitions.

Termios updates flow through `set_termios()`. The function validates job-control permissions with `tty_check_change()`, copies the current termios under `termios_rwsem`, imports the user structure in the requested ABI format, normalizes baud rates, optionally drains output and flushes ldisc buffers under `atomic_write_lock`, and then calls `tty_set_termios()`. `tty_set_termios()` updates `tty->termios`, reapplies locked fields, preserves `ADDRB`, invokes the driver `set_termios` hook or copies hardware bits back, and notifies the active line discipline.

`tty_mode_ioctl()` handles TCGET/TCSET families, locked termios ioctls, legacy sgtty/tchars variants when configured, and soft-carrier changes. `n_tty_ioctl_helper()` adds `TCXONC` flow control, `TCFLSH` flushing, and then delegates to `tty_mode_ioctl()`.

## Dependencies
The file depends on TTY core locking and state, line-discipline references, driver `tty_operations`, termios internal helpers, user-copy routines, capability checks for checkpoint/restore locked termios, signal state, and optional architecture-provided weak termios conversion functions.

## Integration points
Line disciplines call `n_tty_ioctl_helper()` or `tty_mode_ioctl()` to get consistent behavior for common terminal ioctls. Drivers supply hooks such as `chars_in_buffer`, `write_room`, `flush_buffer`, `throttle`, `unthrottle`, `wait_until_sent`, and `set_termios`. The main ioctl dispatcher in `tty_io.c` handles device-specific commands and falls back into this file for mode and flush operations.

## Risks
Termios changes are race-prone because they interact with concurrent writes, driver hardware state, ldisc callbacks, and user-visible ABI variants. Incorrect handling of `termios_locked` can let restricted fields change. Output draining can block or be interrupted. A driver that overstates `write_room()` or mishandles `chars_in_buffer()` can break write guarantees and close timing. Legacy ioctl support has compatibility risk because old interfaces only approximate modern termios state.

## Test/build signals
Build with and without `TCGETS2`, compat termios support, and legacy ioctl definitions. Runtime signals include `stty` changes, baud and frame-size updates, `TCSETSW`/`TCSETSF` drain and flush behavior, `TCXONC` start/stop handling, `TCFLSH`, soft-carrier `TIOCGSOFTCAR`/`TIOCSSOFTCAR`, and driver callbacks observing correct old and new termios values.
