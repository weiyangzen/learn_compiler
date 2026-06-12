# Research: sources/linux/drivers/tty/pty.c

## Purpose
Implements Linux pseudoterminal pairs for both legacy BSD PTYs and Unix98 `/dev/ptmx`/devpts PTYs. It provides the tty operations that connect master and slave endpoints, moves bytes between their flip buffers, handles packet mode, locking, resize notifications, and creates the Unix98 ptmx character device.

## Important APIs/Data Structures
Key state is held in paired `struct tty_struct` objects linked by `tty->link`, with per-end `struct tty_port` buffers. Unix98 mode uses global `ptm_driver`, `pts_driver`, `ptmx_cdev`, and `devpts_mutex`; legacy mode allocates separate master/slave tty drivers. Important entry points include `pty_common_install()`, `pty_open()`, `pty_close()`, `pty_write()`, `pty_resize()`, `ptmx_open()`, and exported `ptm_open_peer()`.

## Control Flow
`pty_init()` initializes legacy and/or Unix98 drivers. For Unix98, opening `/dev/ptmx` allocates a devpts index, calls `tty_init_dev()`, locks the slave, creates the devpts slave dentry, and opens the master. Writes insert data into the peer tty port and push the flip buffer. Close marks I/O errors, wakes readers/writers, tears down devpts state for masters, and vhangups the peer.

## Dependencies
Depends on tty core, tty flip buffers, devpts, cdev/device registration, user-copy helpers, signal delivery, poll flags, and config gates `CONFIG_LEGACY_PTYS`, `CONFIG_UNIX98_PTYS`, and `CONFIG_COMPAT`.

## Integration Points
Registers tty drivers with `tty_register_driver()`, publishes `/dev/ptmx` through `cdev_add()` and `device_create()`, and integrates with devpts allocation/release APIs. Userspace visible ioctls include `TIOCSPTLCK`, `TIOCGPTLCK`, `TIOCPKT`, `TIOCGPKT`, `TIOCGPTN`, and `TIOCSIG`.

## Risks
Pair lifetime is subtle because both endpoints share references, ports, and devpts private data. Packet-mode status updates rely on spinlock and memory-ordering discipline. `ptmx_open()` has several partially initialized error paths where index, file, tty, and devpts references must stay balanced.

## Test/Build Signals
Build coverage comes from enabling Unix98 and/or legacy PTYs. Runtime signals include successful `/dev/ptmx` open, `ptsname()`/slave open, bidirectional reads/writes, packet-mode ioctls, `TIOCSWINSZ` SIGWINCH delivery, and clean devpts removal after last close.
