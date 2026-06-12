# Research: sources/linux/arch/alpha/kernel/srmcons.c

## Purpose
This file implements an SRM callback-backed console and TTY driver for Alpha systems. It allows Linux to use the firmware console for early and optionally ongoing input/output through both the kernel console layer and the TTY subsystem.

## Important APIs/Data Structures
`struct srmcons_private` packages a `tty_port` and polling timer for the single supported device. `srmcons_result` decodes SRM callback return values into payload and status bits. The TTY side is exposed through `srmcons_ops`, while the console side is exposed through the `srmcons` `struct console`.

Key functions are `srmcons_do_receive_chars()`, `srmcons_receive_chars()`, `srmcons_do_write()`, `srmcons_write()`, `srmcons_open()`, `srmcons_close()`, `register_srm_console()`, and `unregister_srm_console()`.

## Control Flow
`srmcons_init()`, registered with `device_initcall`, allocates and registers a one-port TTY driver. Opening the TTY starts a timer-driven polling loop. `srmcons_receive_chars()` tries to acquire `srmcons_callback_lock`, pulls input via `callback_getc()`, feeds characters into the flip buffer, and rearms the timer with a short or long interval depending on whether input was seen.

Writes from either the TTY path or the console path take the same core route through `srmcons_do_write()`. That helper chunks output, writes with `callback_puts()`, injects carriage returns before newlines, and opportunistically polls input so firmware console IO remains responsive.

`register_srm_console()` and `unregister_srm_console()` wrap the console registration side and coordinate `callback_open_console()` / `callback_close_console()`.

## Dependencies
The file depends on the TTY core, console core, timers, spinlocks, and Alpha SRM callback functions for character IO and console open/close operations.

## Integration Points
It is invoked by boot setup in `setup.c` when `srmcons` or `console=srm` is requested. It bridges firmware callbacks into both `/dev/ttyS?`-style kernel TTY infrastructure and printk console output.

## Risks
The driver polls rather than interrupts, so responsiveness and CPU overhead depend on timer behavior. All callback IO is serialized through a spinlock, and any firmware callback instability can affect both console and TTY semantics. The CRLF translation and shared input/output path are also slightly unusual.

## Test/Build Signals
Build signals include `device_initcall(srmcons_init)` and successful registration of the TTY driver and console structure. Runtime signals are early printk visibility, interactive SRM console input, and correct teardown when boot-time setup unregisters or retains the SRM console.
