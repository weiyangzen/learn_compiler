# Research: sources/linux/net/bluetooth/rfcomm/tty.c

## Purpose
`rfcomm/tty.c` implements optional TTY emulation over RFCOMM DLCs, creating `/dev/rfcommN` devices that map TTY reads/writes and modem controls onto RFCOMM data, RPN, and MSC operations.

## Important APIs/Data Structures
- `struct rfcomm_dev` stores a `tty_port`, list node, device id/name, flags/status, source/destination Bluetooth addresses, RFCOMM channel, modem status, owned DLC, tty device, write memory counter, and pending receive queue.
- `rfcomm_dev_ioctl()` handles `RFCOMMCREATEDEV`, `RFCOMMRELEASEDEV`, `RFCOMMGETDEVLIST`, and `RFCOMMGETDEVINFO`.
- TTY operations include install/cleanup/open/close/write/write_room/ioctl/throttle/unthrottle/set_termios/hangup/wait/tiocmget/tiocmset.
- Init/cleanup APIs are `rfcomm_init_ttys()` and `rfcomm_cleanup_ttys()`.

## Control Flow
Device creation copies a user request, checks capabilities, either reuses a connected socket DLC or allocates a new DLC, registers a dynamic TTY device, attaches DLC callbacks, and optionally moves existing socket receive data into the device pending queue. Opening the TTY activates the port, opens the DLC, waits for carrier as `BT_CONNECTED`, copies pending data to the flip buffer, and unthrottles the DLC. Writes allocate skbs bounded by DLC MTU and queue them to the RFCOMM core. DLC data callbacks feed the TTY flip buffer; state callbacks wake open waiters or hang up; modem callbacks update `TIOCM_*` bits. Releasing a device vhangups the TTY and drops port references so destruct can unregister and free it.

## Dependencies
The file depends on the kernel TTY core, dynamic tty devices, sysfs device attributes, HCI route/connection lookup for device reparenting, RFCOMM core DLC APIs, and Bluetooth socket definitions for optional DLC reuse.

## Integration Points
`sock.c` forwards RFCOMM device ioctls here when TTY support is configured. `core.c` calls `rfcomm_init_ttys()` before socket initialization and `rfcomm_cleanup_ttys()` during module exit. Sysfs exposes `address` and `channel` attributes for each rfcomm TTY device.

## Risks
This layer transfers ownership of a DLC from socket mode to TTY mode, which makes refcounting, queue migration, and lock ordering critical. TTY port lifetime interacts with module references and `RFCOMM_RELEASE_ONHUP`. The pending queue hack indicates receive flow control is incomplete. This snapshot contains a duplicated `if (!dev)` in `rfcomm_dev_state_change()`, which is a clear build-quality signal.

## Test/Build Signals
Build requires `CONFIG_BT_RFCOMM_TTY` and `TTY`. Runtime tests should create/release rfcomm devices, reuse a connected DLC, open/close `/dev/rfcommN`, verify sysfs attributes, write and receive MTU-fragmented data, exercise hangup/release-on-HUP, termios-to-RPN translation, modem status get/set, and TTY throttling.
