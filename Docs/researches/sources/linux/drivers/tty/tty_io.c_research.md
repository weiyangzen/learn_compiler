# Research: sources/linux/drivers/tty/tty_io.c

## Purpose
`tty_io.c` is the central TTY core implementation. It presents the VFS-facing character device interface for `/dev/tty`, `/dev/console`, registered TTY drivers, and hung-up TTY file descriptors, while coordinating device lookup, open/reopen, read/write, hangup, resize, ioctl dispatch, Secure Attention Key handling, driver registration, and core class initialization.

## Important APIs/data structures
Important exported APIs include `tty_hangup()`, `tty_vhangup()`, `tty_vhangup_self()`, `tty_do_resize()`, `tty_get_tiocm()`, `tty_get_icount()`, `tty_init_termios()`, `tty_standard_install()`, `tty_init_dev()`, `tty_kref_put()`, `tty_kopen_exclusive()`, `tty_kopen_shared()`, `tty_register_device_attr()`, `tty_unregister_device()`, `__tty_alloc_driver()`, `tty_register_driver()`, `tty_unregister_driver()`, `tty_devnum()`, `tty_default_fops()`, and `do_SAK()`.

The major shared objects are `tty_std_termios`, the global `tty_drivers` list, `tty_mutex`, `tty_fops`, `console_fops`, `hung_up_tty_fops`, `tty_class`, per-file `struct tty_file_private`, `struct tty_struct`, `struct tty_driver`, `struct ktermios`, `struct winsize`, and the global console redirect file protected by `redirect_lock`.

## Control flow
Open begins in `tty_open()`, allocates per-file private state, handles `/dev/tty` through `tty_open_current_tty()`, otherwise resolves a driver with `tty_lookup_driver()`, and either reopens an existing object with `tty_reopen()` or creates one with `tty_init_dev()`. Creation allocates `struct tty_struct`, installs it into the driver, binds a `tty_port`, sets up the line discipline, and returns with the TTY locked for final open processing.

Reads and writes pass through the active line discipline. `tty_read()` waits for an ldisc reference, calls `ld->ops->read`, and updates access time. `tty_write()` uses `file_tty_write()`, serializes via `atomic_write_lock`, copies user iterators into `tty->write_buf`, and calls `ld->ops->write` in bounded chunks. Hangup runs through `__tty_hangup()`: it clears console redirection, converts open file operations to `hung_up_tty_fops`, signals the session, hangs up or reinitializes the ldisc, clears control pids and flow state, and invokes driver hangup/close hooks.

Release is the inverse path. `tty_release()` decrements counts, coordinates PTY peer locking, calls driver close hooks, releases the ldisc, flushes pending work, and eventually `release_tty()` removes driver table entries, cancels buffers, saves termios, and drops krefs.

## Dependencies
The file depends on VFS character-device APIs, device class/sysfs registration, proc/sysctl registration, `tty_ldisc.c`, `tty_ioctl.c`, `tty_jobctrl.c`, `tty_mutex.c`, `tty_port.c`, low-level driver `tty_operations`, console and VT helpers, signal/task walking, module refcounting, user-copy helpers, poll/fasync support, and termios helpers.

## Integration points
Low-level TTY drivers register through `tty_register_driver()` and provide `struct tty_operations`. Line disciplines are reached for read, write, poll, ioctl, hangup, and flush behavior. `/dev/console` integrates with console registration through `console_device()` and `show_cons_active()`. Job-control ioctls are delegated to `tty_jobctrl_ioctl()`, mode ioctls to `tty_mode_ioctl()`, and ldisc changes to `tty_set_ldisc()`.

## Risks
The high-risk areas are lifetime and lock ordering across `tty_mutex`, per-tty `legacy_mutex`, ldisc semaphores, file lists, tasklist locks, console locks, and driver callbacks. Hangup replaces file operations while descriptors may be shared through SCM_RIGHTS. PTY pairs require stable master/slave lock order. Drivers that fail to set `tty->port`, `write_room`, or correct install/remove hooks can turn core assumptions into crashes. TIOCSTI, console redirection, SAK, and session signaling are security-sensitive paths.

## Test/build signals
Build coverage comes from configurations with TTY, VT, console, PTY, compat ioctl, and dynamic TTY drivers. Runtime signals include opening `/dev/tty` and `/dev/console`, registering and unregistering dynamic devices, PTY master/slave reuse, hangup and vhangup behavior, window-size `SIGWINCH`, redirected console writes via `TIOCCONS`, SAK process killing, and sysctls under `dev/tty`.
