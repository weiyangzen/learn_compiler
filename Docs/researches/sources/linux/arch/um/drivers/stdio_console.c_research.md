# Research: sources/linux/arch/um/drivers/stdio_console.c

## Purpose
Primary UML virtual console driver built on the shared line/channel layer.

## Important APIs/data structures
Important elements are the `driver` descriptor, the `vts` line array, `vt_conf`/`def_conf`, console operations, and the mconsole control callbacks `con_config`, `con_get_config`, and `con_remove`.

## Control flow
Late init registers the tty driver for virtual consoles, resolves each line's configuration from command line or Kconfig defaults, installs the `tty` console, and leaves steady-state I/O to `line.c` and `chan_kern.c`. Boot-time `con=` options feed `console_chan_setup`, which updates per-console or default configuration strings before init.

## Dependencies
Depends on `line.c`, `chan.h`, `stdio_console.h`, `mconsole_kern.h`, and the configured channel backends.

## Integration points
This is the default frontend for UML virtual consoles and the main consumer of Kconfig defaults `CONFIG_CON_ZERO_CHAN` and `CONFIG_CON_CHAN`.

## Risks
The code must ignore the standard `console=` kernel parameter while still consuming `con=`. Default selection for tty0 vs other consoles is another user-visible contract that can easily regress.

## Test/build signals
Signals are boot-time console availability, host-device assignment announcements, and working mconsole runtime reconfiguration of virtual consoles.
