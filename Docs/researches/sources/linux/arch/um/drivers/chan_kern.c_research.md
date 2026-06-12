# Research: sources/linux/arch/um/drivers/chan_kern.c

## Purpose
Kernel-half implementation of the UML channel framework. It parses channel strings, opens backend endpoints, wires them to IRQs, handles reads into TTY flip buffers, and tears channels down safely.

## Important APIs/data structures
Important pieces are `open_one_chan`, `enable_chan`, `close_chan`, `parse_chan_pair`, `chan_interrupt`, `chan_config_string`, and the static `chan_table` that maps textual backend names like `fd`, `pty`, `port`, or `tty` to `struct chan_ops` instances.

## Control flow
Configuration enters via `parse_chan_pair`, which creates one or two `struct chan` objects and marks their input/output roles. `enable_chan` opens the backends and calls `line_setup_irq`; read IRQs funnel into `chan_interrupt`, which reads bytes until EAGAIN or EOF and pushes them into the TTY layer; close paths either free IRQs immediately or queue them for later process-context release through `free_irqs`.

## Dependencies
Depends heavily on `chan_user.h` backends, `line.c` IRQ helpers, `os.h` fd primitives, and `irq_kern.h`. It also keys behavior off time-travel mode constants.

## Integration points
This file is shared infrastructure for both `stdio_console.c` and `ssl.c`, and it indirectly reaches backends from `fd.c`, `null.c`, `port_user.c`, `pty.c`, and `tty.c`.

## Risks
The deferred IRQ-free list exists because EOF and disconnects are discovered in IRQ context; removing that discipline would break generic IRQ rules. Another risk is the blocking-output duplicate fd path used in time-travel mode, which changes write IRQ expectations.

## Test/build signals
Good signals are successful `con=` or `ssl=` parsing, working stdin/stdout or pty attachments, correct SIGWINCH registration for primary channels, and clean hangups on EOF.
