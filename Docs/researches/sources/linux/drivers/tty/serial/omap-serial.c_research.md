# Research: sources/linux/drivers/tty/serial/omap-serial.c

## Purpose

`omap-serial.c` implements the dedicated OMAP high speed UART driver rather than using the generic 8250 path. It exists to model OMAP-specific UART behavior: module wakeup, runtime PM, OMAP register layouts, RS-485 GPIO handling, errata workarounds, early console, console polling, and serial-core integration for up to `OMAP_MAX_HSUART_PORTS` ports.

## Important APIs and Data Structures

The main device state is `struct uart_omap_port`, which embeds `struct uart_port` and adds cached UART registers (`ier`, `lcr`, `mcr`, `fcr`, `efr`, `dll`, `dlh`, `mdr1`, `scr`, `wer`), interrupt state, OMAP errata and feature flags, optional RTS GPIO state for RS-485, PM QoS fields, and suspend/runtime context tracking. `struct uart_omap_dma` is present in the port state for historical DMA-related configuration and bookkeeping.

The serial-core surface is `serial_omap_pops`, with callbacks for transmit, receive, modem control, startup/shutdown, termios, PM, port resource hooks, and optional console polling. `serial_omap_reg` registers the tty driver as `OMAP-SERIAL` with `OMAP_SERIAL_NAME` and up to ten ports.

Register access is centralized through `serial_in()` and `serial_out()`, which apply `port.regshift` before doing 16-bit MMIO. `serial_omap_mdr1_errataset()` and `serial_omap_restore_context()` are important hardware-specific helpers for safe MDR1 writes and resume after context loss.

## Control Flow

Module initialization calls `uart_register_driver(&serial_omap_reg)` and then registers `serial_omap_driver` as a platform driver. `serial_omap_probe()` obtains the UART IRQ, optional wake IRQ, device-tree or platform port info, maps the register resource, assigns the serial line from the `serial` alias or platform id, fills `struct uart_port`, initializes runtime PM and PM QoS, detects revision-specific features and errata, adds the port to console lookup storage, and finally calls `uart_add_one_port()`.

Runtime operation is driven by serial-core callbacks. `serial_omap_startup()` enables clocks through runtime PM, programs interrupt masks and FIFO state, and requests the IRQ. `serial_omap_irq()` reads IIR/LSR-style status, dispatches receive line status, receive data, transmit, and modem status handlers, and updates activity/QoS state. Receive paths move data into the tty flip buffer with sysrq and error handling; transmit paths write `x_char` or queued tty data and disable THRI when idle.

Termios setup computes a baud/mode combination, programs divisors, line control, FIFO trigger values, flow control, and OMAP-specific SCR/EFR bits. RS-485 setup is split between `serial_omap_probe_rs485()` and `serial_omap_config_rs485()`, with optional RTS GPIO state updated while UART interrupts are disabled.

## Dependencies

The file depends on Linux serial core, tty flip buffers, platform devices, OF aliases and IRQ parsing, runtime PM, wake IRQ support, GPIO descriptors, PM QoS, and OMAP platform data from `linux/platform_data/serial-omap.h`. It uses standard UART register definitions from `linux/serial_reg.h` plus OMAP-specific offsets and bit definitions.

Build-time behavior changes under `CONFIG_PM`, `CONFIG_PM_SLEEP`, `CONFIG_SERIAL_OMAP_CONSOLE`, `CONFIG_CONSOLE_POLL`, and `CONFIG_OF`. Early console support is declared for `ti,omap2-uart`, `ti,omap3-uart`, and `ti,omap4-uart`.

## Integration Points

The driver binds through `omap_serial_of_match` compatible strings and the platform driver name `OMAP_SERIAL_DRIVER_NAME`. It integrates with `/chosen/stdout-path` and normal console registration through `serial_omap_console`, and with early boot logging through `OF_EARLYCON_DECLARE`.

The serial core calls `serial_omap_pops` for tty operations. Runtime PM calls `serial_omap_runtime_suspend()` and `serial_omap_runtime_resume()`, while system sleep calls `serial_omap_suspend()` and `serial_omap_resume()`. RS-485 integration uses `uart_get_rs485_mode()` and exposes `port.rs485_config`.

## Risks

The MDR1 errata path is timing-sensitive: missing the delay/FIFO-empty sequence can corrupt data. Runtime PM context restore depends on platform context-loss counters, and falls back to unconditional restore when the counter is unavailable. IRQ handling touches cached status bits that can clear on read, so ordering is important.

RS-485 depends on a correctly described RTS GPIO; the driver disables RS-485 support if the GPIO is missing while RS-485 is requested. Console and no-console-suspend behavior interacts with runtime suspend, so regressions can leave the console powered down during suspend/resume paths. Port numbering depends on OF aliases or platform ids and rejects values at or above ten.

## Test and Build Signals

Useful build signals are `CONFIG_SERIAL_OMAP`, `CONFIG_SERIAL_OMAP_CONSOLE`, `CONFIG_CONSOLE_POLL`, `CONFIG_PM`, `CONFIG_PM_SLEEP`, and `CONFIG_OF`. Device-tree probes should cover `ti,omap2-uart`, `ti,omap3-uart`, and `ti,omap4-uart`, including optional wake IRQ and RS-485 GPIO cases.

Runtime validation should exercise probe/remove, console write, earlycon output, RX/TX interrupts, modem status changes, termios baud changes around normal and `OMAP_MODE13X_SPEED` paths, RS-485 enable/disable, suspend/resume with and without wakeup, and runtime PM context-loss restore.
