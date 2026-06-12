# Research: sources/linux/arch/um/drivers/line.c

## Purpose
Generic TTY-line implementation shared by UML virtual consoles and serial lines. It owns the ring buffer, TTY port lifecycle, IRQ handlers, mconsole reconfiguration hooks, and SIGWINCH IRQ bookkeeping.

## Important APIs/data structures
Major entry points are `line_write`, `line_open`, `line_close`, `line_setup`, `line_config`, `register_lines`, `setup_one_line`, `line_remove`, and `register_winch_irq`. Important internals include the 4 KiB circular buffer, `line_interrupt`, `line_write_interrupt`, and `struct winch` management.

## Control flow
Writes try direct channel output first and spill into the ring buffer when blocked; write IRQs flush buffered bytes later. Opens route through `tty_port_open`, whose activate callback calls `enable_chan`, registers SIGWINCH support, and snapshots window size. Reconfiguration through command line or mconsole funnels into `setup_one_line`, which unregisters or re-registers individual tty devices.

## Dependencies
Depends on `chan_kern.c` for channel operations, `irq_kern.h` for fd-backed IRQs, `irq_user.h` for WINCH IRQ constants, and `mconsole_kern.h` for device registration.

## Integration points
This file is the common engine underneath `stdio_console.c` and `ssl.c`. Channel backends from `fd.c`, `pty.c`, `tty.c`, `port_user.c`, and `null.c` all surface here.

## Risks
The buffer and IRQ logic are concurrency sensitive. The code also mixes tty-port lifetime, dynamically created devices, and asynchronous WINCH cleanup; changes here can cause stuck writes, missed wakeups, or leaked resize-helper threads.

## Test/build signals
Signals are usable `/dev/tty*` and `/dev/ttyS*` nodes, correct throttling/unthrottling, dynamic reconfiguration through mconsole, and working resize propagation.
