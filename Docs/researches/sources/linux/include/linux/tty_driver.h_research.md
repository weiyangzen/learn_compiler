# Research: sources/linux/include/linux/tty_driver.h

## Purpose
This header declares the TTY driver abstraction, driver operation table, driver flags/types, allocation helpers, and registration APIs.

## Important APIs/data structures
- `struct tty_operations` contains driver callbacks for lookup, install, open, close, write, ioctl, termios changes, throttling, hangup, modem control, resize, serial configuration, fdinfo, console polling, and proc output.
- `struct tty_driver` stores kref state, cdevs, module owner, names, major/minor ranges, type/subtype, termios defaults, peer driver, flip workqueue, arrays of active TTYs/ports/termios, operation table, and global list node.
- Enums define driver flags, driver type, and driver subtype.
- APIs include `tty_alloc_driver()`, `tty_driver_kref_get/put()`, `tty_set_operations()`, `tty_register_driver()`, `tty_unregister_driver()`, `tty_register_device*()`, and proc registration stubs/helpers.

## Control flow
A TTY provider allocates a driver, sets metadata and operations, registers it with the TTY core, registers per-line devices, services callbacks for open/I/O/control, then unregisters devices and the driver during teardown.

## Dependencies
The header includes export, filesystem, kref, list, cdev, uaccess, termios, and seq_file support. It conditionally includes console polling and proc support through Kconfig.

## Integration points
It integrates serial drivers, PTY drivers, console polling, proc TTY reporting, device nodes, cdev registration, and `struct tty_struct` instances.

## Risks
Operation callbacks must obey TTY locking and lifetime rules. Driver flags change allocation and close behavior. Major/minor ranges and line counts must match registered devices. Missing callbacks can break user-visible terminal semantics.

## Test/build signals
Signals include driver allocation/registration, device node creation, open/write/ioctl/close callback paths, proc output when enabled, console polling builds, and teardown without leaked krefs or cdevs.
