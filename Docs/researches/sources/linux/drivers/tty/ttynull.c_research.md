# Research: sources/linux/drivers/tty/ttynull.c

## Purpose
`ttynull.c` implements a minimal null TTY and console driver. It provides a writable TTY endpoint that discards all output, can be selected as a console device, and uses the generic `tty_port` open, close, and hangup helpers.

## Important APIs/data structures
The file defines `ttynull_open()`, `ttynull_close()`, `ttynull_hangup()`, `ttynull_write()`, `ttynull_write_room()`, `ttynull_device()`, `ttynull_init()`, and `ttynull_exit()`. Its main data structures are the global `ttynull_driver`, global `ttynull_port`, empty `ttynull_port_ops`, `ttynull_ops`, and `ttynull_console`.

## Control flow
Module initialization allocates a one-line driver with reset-termios, real-raw, and unnumbered-node flags. It initializes the global port, sets driver identity, marks the type as `TTY_DRIVER_TYPE_CONSOLE`, starts from `tty_std_termios`, adjusts output flags, installs the `ttynull_ops`, links the port to driver index zero, registers the driver, stores it globally, and registers the console.

Open and close simply delegate to `tty_port_open()` and `tty_port_close()`. Hangup delegates to `tty_port_hangup()`. Writes return the requested count without touching the buffer, and `write_room()` reports a large fixed capacity. Exit unregisters the console, unregisters and drops the TTY driver, and destroys the port.

## Dependencies
The file depends on TTY core driver allocation and registration, `tty_port` helpers, console registration, module init/exit support, and common termios definitions.

## Integration points
The driver registers as a TTY device named `ttynull` and a console named `ttynull`. The console core calls `ttynull_device()` to resolve the backing TTY driver and index. The generic TTY core handles file operations through the installed `tty_operations`.

## Risks
Because all writes are acknowledged and discarded, callers must only use this where loss is intentional. The global single port means there is only one instance. The fixed `write_room()` value is intentionally artificial and should stay consistent with the discard semantics. Init failure paths must destroy the port after failed driver registration.

## Test/build signals
Build with TTY and module support. Runtime signals include successful driver and console registration, opening and closing `/dev/ttynull` if exposed, writes returning full counts, no buffering growth, clean module removal, and successful use as a fallback console sink.
