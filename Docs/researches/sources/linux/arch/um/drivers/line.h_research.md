# Research: sources/linux/arch/um/drivers/line.h

## Purpose
Public data structures and entry points for the shared UML line discipline layer.

## Important APIs/data structures
Defines `struct line_driver` and `struct line`, including the TTY port, IRQ ids, channel list, buffer pointers, delayed work, and associated `mc_device`. Declares all line operations used by the console and serial drivers.

## Control flow
Consumers allocate arrays of `struct line`, then `register_lines` initializes ports and driver state. Runtime I/O goes through the declared methods.

## Dependencies
Depends on tty, workqueue, spinlock, and `mconsole_kern.h` definitions.

## Integration points
Included by `chan.h`, `stdio_console.c`, and `ssl.c` as the common structural contract.

## Risks
Layout changes affect many independently compiled files, especially because comments note that only a small subset of `line_driver` fields are meant to vary after initialization.

## Test/build signals
Primary signal is clean compilation and correct tty driver registration by both stdio and SSL frontends.
