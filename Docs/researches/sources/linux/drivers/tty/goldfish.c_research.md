# Research: sources/linux/drivers/tty/goldfish.c

## Purpose
This file implements the Goldfish virtual platform TTY driver used by Android emulator environments. It exposes Goldfish/Ranchu TTY devices as dynamic `ttyGF*` serial-like TTYs, supports console registration for each probed line, handles MMIO command registers and IRQ-driven input, and optionally provides an early console for `google,goldfish-tty` device-tree nodes.

## Important APIs and Data Structures
- `struct goldfish_tty` stores per-line state: `tty_port`, spinlock, MMIO base, IRQ, console object, device version, and backing device pointer.
- MMIO helpers are `do_rw_io()`, `goldfish_tty_rw()`, and `goldfish_tty_do_write()`, using Goldfish register offsets and commands.
- Interrupt and TTY callbacks include `goldfish_tty_interrupt()`, `goldfish_tty_activate()`, `goldfish_tty_shutdown()`, `goldfish_tty_open()`, `goldfish_tty_close()`, `goldfish_tty_hangup()`, `goldfish_tty_write()`, `goldfish_tty_write_room()`, and `goldfish_tty_chars_in_buffer()`.
- Driver lifecycle helpers are `goldfish_tty_create_driver()`, `goldfish_tty_delete_driver()`, `goldfish_tty_probe()`, and `goldfish_tty_remove()`.
- Optional early console support is declared through `OF_EARLYCON_DECLARE(early_gf_tty, "google,goldfish-tty", gf_earlycon_setup)`.

## Control Flow
Probe maps the MMIO resource, obtains the IRQ, assigns a line number from the platform device ID or a running counter, lazily creates the global TTY driver on the first device, initializes the per-line port and register state, reads the device version, configures DMA for Ranchu versions greater than zero, disables device interrupts, requests the shared IRQ, registers the TTY device, registers a matching console, and stores driver data. Remove unregisters the console and TTY device, unmaps MMIO, frees the IRQ, destroys the port, and deletes the global driver when the last line is gone.

Reads are IRQ-driven: the interrupt handler reads `BYTES_READY`, prepares flip-buffer space, asks the device to read into that buffer through `goldfish_tty_rw()`, and pushes the flip buffer. Writes call `goldfish_tty_do_write()`, which programs data pointer/length and a write command. Version 0 devices receive virtual addresses directly; newer Ranchu devices receive DMA addresses, so `goldfish_tty_rw()` maps and unmaps page-bounded chunks before issuing MMIO commands. Port activation and shutdown simply enable or disable device interrupts.

## Dependencies
The file depends on Linux platform-device, interrupt, TTY, TTY flip-buffer, console, I/O memory, DMA mapping, serial-core early console, and Goldfish helper APIs such as `gf_ioread32()`, `gf_iowrite32()`, and `gf_write_ptr()`. It binds to Open Firmware compatible string `google,goldfish-tty`. Kconfig selects `SERIAL_CORE`, `SERIAL_CORE_CONSOLE`, and optionally `SERIAL_EARLYCON`.

## Integration Points
`CONFIG_GOLDFISH_TTY` selects this object from `drivers/tty/Makefile`. Device-tree matching binds platform devices to `goldfish_tty_platform_driver`. The TTY core sees a dynamic real-raw driver named `goldfish` with device names `ttyGF`. The console layer receives one `struct console` per probed line, and early console integration uses serial-core `uart_console_write()` on the mapped earlycon port.

## Risks
The driver returns a very large constant write room and treats writes as completed once commands are issued, so backpressure depends on emulator semantics rather than TTY buffering. DMA mapping is performed synchronously around each MMIO command; if the device operation is asynchronous, unmapping immediately would be unsafe, so correctness depends on the virtual device completing the operation before the command write returns. Global driver creation/deletion is protected by `goldfish_tty_lock`, but line counters and platform IDs must remain consistent across probe/remove. `chars_in_buffer()` reports `BYTES_READY`, which is an RX-ready register rather than a true TX-drain indicator.

## Test/Build Signals
Build signals include successful builds with `CONFIG_GOLDFISH_TTY` and optional `CONFIG_GOLDFISH_TTY_EARLY_CONSOLE`. Runtime signals include binding to `google,goldfish-tty` nodes, creation of `/dev/ttyGF*`, console output on registered `ttyGF` consoles, IRQ-driven input appearing in the TTY, correct operation on both version 0 virtual-address devices and version 1 DMA-backed Ranchu devices, and early console output when configured.
